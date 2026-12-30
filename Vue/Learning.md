# Vue Learning Handbook

Topic-wise notes for updating an input field when a button outside the input is clicked.

## Table of Contents

- [Vue 3 with Composition API](#vue-3-with-composition-api)
- [Vue 3 with Options API](#vue-3-with-options-api)
- [Direct DOM Access with Template Refs](#direct-dom-access-with-template-refs)
- [Vue 2 with Options API](#vue-2-with-options-api)
- [Choosing the Approach](#choosing-the-approach)

---

## Vue 3 with Composition API

Assume an input initially displays 123. Clicking a button should change it to 456.

Use ref() for reactive state and v-model to connect the input to that state.

    <template>
      <input id="1" v-model="inputValue" />
      <button @click="updateValue">Update Value</button>
    </template>

    <script setup>
    import { ref } from 'vue';

    const inputValue = ref('123');

    function updateValue() {
      inputValue.value = '456';
    }
    </script>

- ref() creates a reactive value.
- In JavaScript, read or update the value using inputValue.value.
- In the template, Vue automatically unwraps refs, so use inputValue with v-model.
- v-model keeps the input and reactive state synchronized.

## Vue 3 with Options API

The Options API provides reactive data and methods on the component instance.

    <template>
      <input id="1" v-model="inputValue" />
      <button @click="updateValue">Update Value</button>
    </template>

    <script>
    export default {
      data() {
        return {
          inputValue: '123'
        };
      },
      methods: {
        updateValue() {
          this.inputValue = '456';
        }
      }
    };
    </script>

## Direct DOM Access with Template Refs

Use a template ref when imperative DOM access is required, such as focusing the input.

    <template>
      <input id="1" ref="myInput" value="123" />
      <button @click="updateValue">Update Value</button>
    </template>

    <script setup>
    import { ref } from 'vue';

    const myInput = ref(null);

    function updateValue() {
      if (myInput.value) {
        myInput.value.value = '456';
      }
    }
    </script>

There are two value accesses:
- myInput.value is the referenced input element.
- myInput.value.value is the input element's DOM value.

This changes the DOM directly and does not update a separate reactive model. Prefer v-model for normal form state.

## Vue 2 with Options API

Vue 2 commonly uses the Options API with data() and methods.

    <template>
      <div>
        <input id="1" v-model="inputValue" />
        <button @click="updateValue">Update Value</button>
      </div>
    </template>

    <script>
    export default {
      data() {
        return {
          inputValue: '123'
        };
      },
      methods: {
        updateValue() {
          this.inputValue = '456';
        }
      }
    };
    </script>

## Choosing the Approach

| Approach | Best suited for |
|---|---|
| Vue 3 Composition API with ref and v-model | Reactive input state in Composition API components. |
| Vue 3 Options API with data and v-model | Reactive input state in Options API components. |
| Vue 2 Options API with data and v-model | Reactive input state in Vue 2 applications. |
| Template ref | Imperative DOM tasks such as focus or third-party integration. |

**Key idea:** Use v-model for ordinary form input state. Use a template ref only when direct access to the DOM element is actually required.
