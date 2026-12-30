# Vue Revision Handbook

Quick revision: update an input from 123 to 456 when a button is clicked.

## Table of Contents

- [Vue 3 Composition API](#vue-3-composition-api--recommended)
- [Vue 3 Options API](#vue-3-options-api)
- [Vue 2 Options API](#vue-2-options-api)
- [Template refs](#template-ref--direct-dom-access)
- [Quick comparison](#quick-comparison)
- [Interview questions](#interview-questions)

---

## Vue 3 Composition API — recommended

    <input v-model="inputValue" />
    <button @click="updateValue">Update</button>

    import { ref } from 'vue';

    const inputValue = ref('123');

    function updateValue() {
      inputValue.value = '456';
    }

- ref() creates reactive state.
- In script, use inputValue.value.
- In templates, Vue automatically unwraps refs.
- v-model keeps the input synchronized with the reactive state.

## Vue 3 Options API

    data() {
      return { inputValue: '123' };
    },
    methods: {
      updateValue() {
        this.inputValue = '456';
      }
    }

Use v-model on the input.

## Vue 2 Options API

The same data() and methods pattern works in Vue 2:

    data() {
      return { inputValue: '123' };
    },
    methods: {
      updateValue() {
        this.inputValue = '456';
      }
    }

## Template ref — direct DOM access

    const myInput = ref(null);

    function updateValue() {
      if (myInput.value) {
        myInput.value.value = '456';
      }
    }

Use a template ref for imperative DOM tasks, not routine form state.

## Quick comparison

| v-model | Template ref |
|---|---|
| Reactive state binding. | Direct DOM element access. |
| Recommended for normal form fields. | Useful for focus and DOM integrations. |
| State updates flow through Vue reactivity. | DOM changes do not automatically update a separate reactive model. |

## Interview questions

1. **What does v-model do?** It creates two-way binding between a form input and reactive component state.
2. **How do you update a Vue 3 ref in script?** Assign to its .value property.
3. **Why does the template use inputValue instead of inputValue.value?** Vue automatically unwraps refs in templates.
4. **What is a template ref?** A reference to a rendered DOM element or component instance.
5. **When should you use a template ref?** For imperative tasks such as focusing an element or integrating with a DOM-based library.
