# Vue Revision Handbook

Quick revision: update an input from 123 to 456 when a button is clicked.

## Table of Contents

- [Vue 3 Composition API](#vue-3-composition-api--recommended)
- [Vue 3 Options API](#vue-3-options-api)
- [Vue 2 Options API](#vue-2-options-api)
- [Template refs](#template-ref--direct-dom-access)
- [Quick comparison](#quick-comparison)
- [Computed properties and watchers](#vue-computed-properties-and-watchers)
- [Lifecycle hooks](#vue-lifecycle-hooks)
- [Component communication](#vue-component-communication)
- [Component registration and advanced components](#component-registration-and-advanced-components)
- [HTTP requests](#http-requests-fetch-vs-axios)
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

## Vue Computed Properties and Watchers

| Concept | Remember |
|---|---|
| computed | Cached derived value based on reactive dependencies. |
| watch | Runs a callback when an explicitly watched source changes. |
| watchEffect | Runs immediately and tracks reactive dependencies accessed by the effect. |

**Computed vs watch:** computed derives a value; watch performs a side effect in response to a change.

## Vue Lifecycle Hooks

| Stage | Vue 3 Options API | Vue 3 Composition API |
|---|---|---|
| Creation initialization | beforeCreate / created | setup() |
| Before mount | beforeMount | onBeforeMount |
| Mounted | mounted | onMounted |
| Before update | beforeUpdate | onBeforeUpdate |
| Updated | updated | onUpdated |
| Before unmount | beforeUnmount | onBeforeUnmount |
| Unmounted | unmounted | onUnmounted |

Vue 2 uses beforeDestroy and destroyed instead of Vue 3 beforeUnmount and unmounted.

## Vue Component Communication

| Concept | Remember |
|---|---|
| Props | Parent passes data to child. |
| Custom events | Child emits an event for the parent to handle. |
| Prop drilling | Passing data through components that do not need it so a deep descendant can receive it. |
| provide | Makes a value available to descendant components. |
| inject | Reads a value provided by an ancestor or the app. |
| Slots | Parent supplies content to a child component's slot outlet. |
| Prop fallthrough | Undeclared attributes/listeners can fall through to the component root. |
| v-bind="object" | Binds an object's key/value pairs as component props/attributes. |

## Component Registration and Advanced Components

| Concept | Remember |
|---|---|
| Global component | Registered on the app and available throughout that app. |
| Local component | Registered/imported only where needed. |
| KeepAlive | Caches inactive dynamic component instances. |
| Teleport | Renders part of a component's template elsewhere in the DOM. |

## HTTP Requests: Fetch vs Axios

| Fetch | Axios |
|---|---|
| Native browser API. | Third-party package. |
| Parse response using response.json(). | Commonly exposes parsed response data on response.data. |
| Check response.ok for HTTP failures. | Non-2xx responses reject by default. |
| JSON body usually uses JSON.stringify(). | Object data is usually serialized automatically. |

Common HTTP methods: GET (retrieve), POST (submit/create), PUT (replace), PATCH (partial update), DELETE (delete).

## Interview questions

6. **What is the difference between computed and watch?** A computed property derives and caches a value; watch performs side effects when a source changes.
7. **What is the difference between watch and watchEffect?** watch observes an explicit source; watchEffect tracks dependencies accessed while its callback runs.
8. **What is prop fallthrough?** Undeclared attributes and listeners can be applied to a component's root element.
9. **What is provide/inject used for?** Sharing a value from an ancestor with descendants without forwarding props through every intermediate component.
10. **What is a slot?** A placeholder in a child component where parent-provided content is rendered.
11. **What is KeepAlive?** A built-in component that caches inactive dynamic component instances.
12. **What is Teleport?** A feature that renders a component's DOM content in another DOM location while retaining the Vue component relationship.
13. **What is the difference between Fetch and Axios?** Fetch is a native browser API; Axios is a third-party library with different default response/error handling.

1. **What does v-model do?** It creates two-way binding between a form input and reactive component state.
2. **How do you update a Vue 3 ref in script?** Assign to its .value property.
3. **Why does the template use inputValue instead of inputValue.value?** Vue automatically unwraps refs in templates.
4. **What is a template ref?** A reference to a rendered DOM element or component instance.
5. **When should you use a template ref?** For imperative tasks such as focusing an element or integrating with a DOM-based library.
