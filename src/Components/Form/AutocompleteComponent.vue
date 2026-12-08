<script>
export default {
    name: 'AutocompleteComponent',
    props: {
        modelValue: {
            type: [String, Number],
            required: false,
            default: '',
        },
        text: {
            type: String,
            required: false,
            default: '',
        },
        domain: {
            type: String,
            required: false,
            default: '',
        },
        url: {
            type: String,
            required: false,
            default: '',
        },
        options: {
            type: Array,
            required: false,
            default() {
                return [];
            },
        },
        limit: {
            type: Number,
            required: false,
            default: 20,
        },
        placeholder: {
            type: String,
            required: false,
            default: '',
        },
        input_class: {
            type: String,
            required: false,
            default: 'input',
        },
        min_characters: {
            type: Number,
            required: false,
            default: 2,
        },
        search_params: {
            type: Object,
            required: false,
            default() {
                return {};
            },
        },
        autosearch: {
            type: Boolean,
            required: false,
            default: false,
        },
        autosearch_limit: {
            type: Number,
            required: false,
            default: 10,
        },
        autosearch_params: {
            type: Object,
            required: false,
            default() {
                return {};
            },
        },
        autoselect: {
            type: Boolean,
            required: false,
            default: false,
        },
        clear_on_select: {
            type: Boolean,
            required: false,
            default: false,
        },
        selected: {
            type: Array,
            required: false,
            default() {
                return [];
            },
        },
        excluded: {
            type: Array,
            required: false,
            default() {
                return [];
            },
        },
        //offer to create the typed term when nothing matches it exactly.
        //with domain/url it is posted to create_url (or /{domain}/create) and the new item's id becomes the value.
        //with local options the term itself becomes the value.
        create: {
            type: Boolean,
            required: false,
            default: false,
        },
        create_url: {
            type: String,
            required: false,
            default: '',
        },
        //leaving the input commits what was typed: an exact match is selected, anything else is created
        //(when create is on) and an emptied input clears the value. so a typed term is never silently dropped.
        create_on_blur: {
            type: Boolean,
            required: false,
            default: false,
        },
    },
    emits: ['update:modelValue', 'select', 'create'],
    data() {
        return {
            term: this.text,
            committed: this.text,
            results: false,
            results_visible: false,
            creating: false,
            watch: true,
        }
    },
    computed: {
        is_local() {
            return !this.domain && !this.url;
        },

        exact_match() {
            let term = this.term.trim().toLowerCase();
            if ( !term ) {
                return false;
            }

            let pool = this.is_local ? this.options : (this.results || []);
            return pool.find(result => `${result.text}`.trim().toLowerCase() == term) || false;
        },

        can_create() {
            return this.create && this.term.trim() !== '' && !this.exact_match;
        },
    },
    methods: {
        async search(is_autosearch = false) {
            if ( !is_autosearch && this.term.length < this.min_characters ) {
                this.results = false;
                this.results_visible = false;
                return;
            }

            if ( this.is_local ) {
                return this.searchOptions(is_autosearch);
            }

            let params = {
                term: this.term,
                limit: is_autosearch ? this.autosearch_limit : this.limit,
                ...this.search_params,
            };

            if ( is_autosearch ) {
                params = {
                    term: '',
                    limit: is_autosearch ? this.autosearch_limit : this.limit,
                    ...this.search_params,
                    ...this.autosearch_params
                };
            }

            if ( this.selected.length ) {
                params.selected = this.selected;
            }

            if ( this.excluded.length ) {
                params.excluded = this.excluded;
            }

            let data = await Request.get(this.url ? this.url : `/${this.domain}/search`, params);
            this.results = data.items;
            this.results_visible = is_autosearch ? false : true;

            if  ( this.autoselect && this.results.length == 1 ) {
                this.select(this.results[0]);
            }
        },

        //show_all lists every option regardless of the term, e.g. when reopening a filled input
        searchOptions(is_autosearch, show_all = false) {
            let term = show_all ? '' : this.term.toLowerCase();
            let results;

            if ( term != '' ) {
                results = this.options.filter(option => {
                    return `${option.text}`.toLowerCase().startsWith(term);
                });

                let starting_values = results.map(result => result.value);
                let results_containing = this.options.filter(option => {
                    return `${option.text}`.toLowerCase().includes(term) && !starting_values.includes(option.value);
                });

                results = results.concat(results_containing);
            }
            else {
                results = this.options;
            }

            let selected_values = this.selected.map(item => typeof item == 'object' ? item.value : item);
            this.results = results.map(result => {
                return { ...result, selected: selected_values.includes(result.value) };
            });

            this.results_visible = is_autosearch ? false : true;

            if  ( this.autoselect && this.results.length == 1 ) {
                this.select(this.results[0]);
            }
        },

        open() {
            if ( this.is_local && this.term.length >= this.min_characters ) {
                this.searchOptions(false, this.term == this.committed);
                return;
            }

            this.results_visible = true;
        },

        async emitValue(value, result) {
            this.watch = false;

            this.$emit('update:modelValue', value);
            this.$emit('select', result);

            await this.$nextTick();
            this.watch = true;
        },

        async select(result) {
            if ( this.clear_on_select ) {
                this.term = '';
                this.results = false;
            }
            else {
                this.term = `${result.text}`;
            }

            this.committed = this.term;
            this.results_visible = false;

            await this.emitValue(result.value, result);

            if ( this.autosearch && this.clear_on_select ) {
                this.search(true);
            }
        },

        async createItem() {
            if ( !this.can_create || this.creating ) {
                return;
            }

            this.creating = true;
            let term = this.term.trim();

            try {
                let value = term;

                if ( !this.is_local ) {
                    let data = await Request.post(this.create_url ? this.create_url : `/${this.domain}/create`, {
                        autocomplete_term: term,
                    });

                    value = data.item.id;
                }

                let result = { text: term, value, created: true };

                this.term = this.clear_on_select ? '' : term;
                this.committed = this.term;
                this.results = false;
                this.results_visible = false;

                this.$emit('create', result);
                await this.emitValue(value, result);
            }
            finally {
                this.creating = false;
            }
        },

        //enter picks the exact match, or creates the term
        enter() {
            if ( this.exact_match ) {
                return this.select(this.exact_match);
            }

            if ( this.can_create ) {
                return this.createItem();
            }
        },

        blur() {
            if ( !this.create_on_blur || this.term == this.committed ) {
                return;
            }

            if ( this.term.trim() == '' ) {
                return this.reset();
            }

            return this.enter();
        },

        async reset() {
            this.term = '';
            this.committed = '';
            this.results = false;
            this.results_visible = false;

            await this.emitValue('', false);
        },

        async clear() {
            await this.reset();
            this.$refs.input.focus();

            if ( this.autosearch ) {
                this.search(true);
            }
        },

        hide() {
            this.results_visible = false;
        },

        async setTerm() {
            if ( this.modelValue === null || this.modelValue === '' || this.text ) {
                this.term = this.text;
                this.committed = this.term;
                return;
            }

            if ( this.is_local ) {
                let option = this.options.find(option => option.value == this.modelValue);

                //a created value isn't among the options until the parent adds it
                this.term = option ? `${option.text}` : (this.create ? `${this.modelValue}` : '');
                this.committed = this.term;
                return;
            }

            let data = await Request.get(this.url ? this.url : `/${this.domain}/search`, { id: this.modelValue, limit: 1 });
            if ( data.items.length ) {
                this.term = data.items[0].text;
                this.committed = this.term;
            }
        },
    },
    async mounted() {
        await this.setTerm();

        if ( this.term == '' && (this.autosearch || this.options.length) ) {
            this.search(true);
        }
    },
    watch: {
        modelValue() {
            if ( !this.watch ) {
                return;
            }

            this.setTerm();
        },

        search_params() {
            if ( this.autosearch ) {
                this.search(true);
            }
        },

        options() {
            if ( this.is_local ) {
                this.search(!this.results_visible);
            }
        },

        selected() {
            if ( this.autosearch || this.options.length ) {
                this.search(true);
            }
        },

        excluded() {
            if ( this.autosearch || this.options.length ) {
                this.search(true);
            }
        },
    },
}
</script>

<template>
<div class="autocomplete">
    <input type="text" :class="input_class"
        :placeholder="this.placeholder || __('Search '+Str.ucwords(this.domain.replace('/', ' ')))"
        v-model="term"
        ref="input"
        autocomplete="off"
        @input="search(false)"
        @click="open"
        @blur="blur"
        @keydown.enter.prevent="enter"
        @keydown.esc="hide"
    />

    <!-- mousedown.prevent keeps focus in the input, so picking a result doesn't blur (and commit) first -->
    <div class="autocomplete__results"
        v-show="results_visible"
        v-closable="{exclude: ['input'], handler: 'hide'}"
        v-if="results !== false && (results.length || term.trim() !== '')"
        @mousedown.prevent
    >
        <template v-for="result in results" :key="result.value">
            <a @click="select(result)" class="autocomplete__result" v-if="!result.selected">
                {{ result.text }}
            </a>
            <div @click="hide" class="autocomplete__result autocomplete__result--selected" v-else>
                {{ result.text }} <sprite id="check" />
            </div>
        </template>

        <a @click="createItem" class="autocomplete__result autocomplete__create" v-if="can_create">
            {{ __('Create') }} "{{ term.trim() }}"
        </a>
        <div class="autocomplete__result autocomplete__empty" v-else-if="!results.length">
            <t>No results.</t>
        </div>
    </div>

    <a @mousedown.prevent @click="clear" v-show="term" class="autocomplete__clear">
        <sprite id="x" />
    </a>
</div>
</template>
