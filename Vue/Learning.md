# Vue Learning Handbook

Topic-wise notes for updating an input field when a button outside the input is clicked.

## Table of Contents

- [Vue 3 with Composition API](#vue-3-with-composition-api)
- [Vue 3 with Options API](#vue-3-with-options-api)
- [Direct DOM Access with Template Refs](#direct-dom-access-with-template-refs)
- [Vue 2 with Options API](#vue-2-with-options-api)
- [Choosing the Approach](#choosing-the-approach)
- [Diagrams](#vue-diagrams)
- [Different Ways of Using Vue](#different-ways-of-using-vue)
- [Computed Properties](#computed-properties)
- [Watchers](#watchers)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Multiple Vue Apps vs Multiple Components](#multiple-vue-apps-vs-multiple-components)
- [Prop and Event Fallthrough](#prop-and-event-fallthrough)
- [Binding All Props with v-bind](#binding-all-props-with-v-bind)
- [Provide and Inject](#provide-and-inject)
- [Global and Local Components](#global-and-local-components)
- [Slots](#slots)
- [KeepAlive](#keepalive)
- [Teleport](#teleport)
- [HTTP Requests and HTTP Methods](#http-requests-and-http-methods)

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

## Vue Diagrams

### Different ways of using Vue

![Different ways of using Vue](images/vue-usage-modes.svg)

### Vue component lifecycle

![Vue component lifecycle](images/vue-component-lifecycle.svg)

## Different Ways of Using Vue

Vue can be used in two common ways:

| Approach | Description |
|---|---|
| Widget / progressive enhancement | Vue controls selected parts of an existing HTML page. Other parts may still be rendered by a backend server or another technology. |
| Single-Page Application (SPA) | One Vue application controls the frontend UI and updates views as users navigate and interact. |

A project can mount more than one independent Vue application on separate page areas, but independent Vue apps do not automatically share a component tree or provide/inject context. For one connected interface, the usual approach is one root Vue app made up of multiple components.

## Computed Properties

A **computed property** derives a value from reactive state. Vue caches the result and recalculates it when its reactive dependencies change.

### Options API example

    export default {
      data() {
        return {
          firstName: 'Alex',
          lastName: 'Morgan'
        };
      },
      computed: {
        fullName() {
          return this.firstName + ' ' + this.lastName;
        }
      }
    };

Template:

    <h1>{{ fullName }}</h1>

A computed property is accessed like a property in the template; it is not normally called as a method.

### Composition API example

    import { ref, computed } from 'vue';

    const firstName = ref('Alex');
    const lastName = ref('Morgan');

    const fullName = computed(() =>
      firstName.value + ' ' + lastName.value
    );

In script, read the computed ref using fullName.value. In a template, Vue unwraps it automatically.

### Writable computed property

A computed property can define both get and set when a derived value must also support controlled writes.

    const fullName = computed({
      get() {
        return firstName.value + ' ' + lastName.value;
      },
      set(value) {
        const parts = value.split(' ');
        firstName.value = parts[0] || '';
        lastName.value = parts.slice(1).join(' ');
      }
    });

Use computed for derived values. Avoid using it to perform side effects.

## Watchers

A **watcher** runs code when a reactive source changes. It is useful for side effects such as fetching data, updating an external system or performing asynchronous work.

### Options API example

    export default {
      data() {
        return {
          question: ''
        };
      },
      watch: {
        question(newQuestion, oldQuestion) {
          if (newQuestion.includes('?')) {
            this.getAnswer();
          }
        }
      },
      methods: {
        getAnswer() {
          // Perform the required side effect.
        }
      }
    };

### Composition API example

    import { ref, watch } from 'vue';

    const question = ref('');

    watch(question, (newQuestion, oldQuestion) => {
      if (newQuestion.includes('?')) {
        getAnswer();
      }
    });

- watch() observes an explicitly selected source.
- watchEffect() runs immediately and tracks reactive values accessed while its effect executes.
- A watcher callback can receive new and old values.
- Watchers can be configured for immediate execution and different flush timing.
- Watchers created synchronously in setup are normally stopped when their component is unmounted.

**Computed vs watcher:** Use computed to calculate a value from other values. Use watch when a change must trigger a side effect.

## Lifecycle Hooks

Vue components pass through lifecycle stages as they are created, mounted, updated and unmounted.

### Vue 3 lifecycle sequence

| Stage | Options API hook | Composition API hook | Purpose |
|---|---|---|---|
| Before creation | beforeCreate | No separate equivalent required; setup runs before Options API creation hooks. | Runs during instance initialization. |
| Created | created | No separate equivalent required; setup is the place for Composition API initialization. | Reactive state and options are initialized. |
| Before mount | beforeMount | onBeforeMount | Before the initial DOM nodes are inserted. |
| Mounted | mounted | onMounted | After the component DOM has been inserted. |
| Before update | beforeUpdate | onBeforeUpdate | Before the component DOM is patched due to reactive state changes. |
| Updated | updated | onUpdated | After the component DOM has been patched. |
| Before unmount | beforeUnmount | onBeforeUnmount | Just before the component is removed. |
| Unmounted | unmounted | onUnmounted | After the component has been removed; clean up manually managed resources. |

### Lifecycle flow

1. Vue creates the component instance and initializes its state.
2. Vue prepares the template/render function and performs the initial render.
3. The component is mounted into the DOM.
4. Reactive changes can trigger a re-render and DOM update.
5. When removed, the component is unmounted and cleanup hooks run.

The lifecycle diagrams in the supplied document (pages 3–4) show the initial creation/mount path, the repeated update cycle, and the unmount path.

### Vue 2 lifecycle naming

Vue 2 uses beforeDestroy and destroyed where Vue 3 uses beforeUnmount and unmounted. Do not mix these hook names between major versions.

## Multiple Vue Apps vs Multiple Components

- Multiple Vue apps are separate instances created with createApp().
- A typical SPA creates one root app and builds the interface from many components.
- Components inside the same app can communicate through props, emitted events, provide/inject and shared state.
- Separate app instances do not share a component tree or app-level provide/inject context automatically.

For one connected UI, prefer one root app with multiple components rather than mounting several independent apps just to split the interface into pieces.

## Prop and Event Fallthrough

Vue supports **attribute fallthrough**: attributes and listeners passed to a component but not declared as props or emitted events can be applied to the component's root element.

Example:

    <!-- BaseButton.vue -->
    <template>
      <button>
        <slot></slot>
      </button>
    </template>

Parent usage:

    <BaseButton type="submit" @click="save">
      Save
    </BaseButton>

If BaseButton has a single root button, the type attribute and click listener can fall through to that root button.

### Accessing fallthrough attributes

In the Options API, fallthrough attributes are available through $attrs. In the Composition API, use useAttrs().

    import { useAttrs } from 'vue';

    const attrs = useAttrs();

By default, Vue applies fallthrough attributes to the root element. Set inheritAttrs: false when you want to control where they are applied manually, for example with v-bind="$attrs".

Multiple-root components do not have one automatic root target for fallthrough attributes; bind attributes explicitly where required.

## Binding All Props with v-bind

When an object contains properties that match the child component's props, you can pass them together using v-bind.

Child component:

    <template>
      <h2>{{ firstName }} {{ lastName }}</h2>
    </template>

    <script>
    export default {
      props: ['firstName', 'lastName']
    };
    </script>

Parent component:

    <template>
      <UserData v-bind="person" />
    </template>

    <script>
    export default {
      data() {
        return {
          person: {
            firstName: 'Max',
            lastName: 'Schwarz'
          }
        };
      }
    };
    </script>

This is equivalent to binding each property separately:

    <UserData
      :first-name="person.firstName"
      :last-name="person.lastName"
    />

## Provide and Inject

Props are a common way to pass data from parent to child. When a deeply nested descendant needs data from an ancestor, passing props through every intermediate component can create **prop drilling**.

**provide/inject** allows an ancestor to provide a value that a descendant can inject without every intermediate component forwarding it.

### Options API example

Provider:

    export default {
      provide() {
        return {
          message: 'Hello from an ancestor'
        };
      }
    };

Descendant:

    export default {
      inject: ['message'],
      mounted() {
        console.log(this.message);
      }
    };

### Composition API example

    import { provide, inject, ref } from 'vue';

    const theme = ref('dark');
    provide('theme', theme);

    // In a descendant component:
    const theme = inject('theme', 'light');

When a ref is provided, descendants receive the ref and can react to its value. Prefer keeping mutations in the provider and exposing a function for descendants when shared state should be changed centrally.

### App-level provide

    import { createApp } from 'vue';

    const app = createApp(App);
    app.provide('appMessage', 'Hello from the app');

App-level provided values can be injected by components in that app.

## Global and Local Components

| Registration | Meaning |
|---|---|
| Global registration | A component is registered on the app and can be used by components in that app. |
| Local registration | A component is imported/registered only where it is needed. |

Global registration example:

    import { createApp } from 'vue';
    import BaseButton from './components/BaseButton.vue';

    const app = createApp(App);
    app.component('BaseButton', BaseButton);

Local registration with Options API:

    import BaseButton from './BaseButton.vue';

    export default {
      components: {
        BaseButton
      }
    };

In Composition API with script setup, an imported component can be used directly in the template without a separate components registration object.

Prefer local registration for components used in only a few places; it makes dependencies easier to see and can support better code organization.

## Slots

A **slot** is a placeholder in a child component where parent-provided content is rendered.

Child component:

    <template>
      <button class="fancy-btn">
        <slot>Default button text</slot>
      </button>
    </template>

Parent usage:

    <FancyButton>
      Click me!
    </FancyButton>

If the parent does not provide slot content, the fallback content inside slot is shown.

Vue also supports:
- **Named slots:** Multiple named content areas, selected using v-slot or #name.
- **Scoped slots:** Child components expose data to the parent-provided slot content through slot props.

Slots let reusable components control structure while the parent supplies the content.

## KeepAlive

KeepAlive is a built-in wrapper component that caches inactive dynamic component instances instead of destroying them every time the active component changes.

    <KeepAlive>
      <component :is="activeComponent" />
    </KeepAlive>

Common use cases:
- Preserve form input when switching between components.
- Retain local component state and scroll-related state.
- Avoid repeating expensive component setup when switching back and forth.

When a cached component is inactive, it is deactivated rather than unmounted. Vue provides onActivated/onDeactivated Composition API hooks (and activated/deactivated Options API hooks) for these transitions.

Do not cache every component indiscriminately; cached components retain memory and state.

## Teleport

Teleport allows a component to render part of its template in a different location in the DOM while keeping it in the same Vue component hierarchy.

    <Teleport to="body">
      <div class="modal">
        Modal content
      </div>
    </Teleport>

Common use cases include modals, dialogs, tooltips and overlays that need to escape an ancestor's CSS stacking or overflow context.

Teleport changes where the DOM is rendered; it does not move the component to a different Vue app or break its component ownership.

## HTTP Requests and HTTP Methods

A frontend can call a backend REST API using HTTP methods. The server defines the endpoints and decides how to process each request.

| Method | Common purpose |
|---|---|
| GET | Retrieve data. |
| POST | Submit data, commonly to create a resource or trigger an operation. |
| PUT | Replace a resource representation. |
| PATCH | Partially update a resource. |
| DELETE | Request deletion of a resource. |

An endpoint is commonly identified by an HTTP method and URL. For example, GET /api/products can retrieve products, while POST /api/products can submit a new product.

### Using the native Fetch API

Fetch is built into modern browsers and does not require installing another package.

    const response = await fetch('/api/surveys');

    if (!response.ok) {
      throw new Error('Request failed: ' + response.status);
    }

    const surveys = await response.json();

### Sending JSON with Fetch

    const response = await fetch('/api/surveys', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        name: enteredName,
        rating: chosenRating
      })
    });

    if (!response.ok) {
      throw new Error('Request failed: ' + response.status);
    }

### Using Axios

Axios is a third-party HTTP client and must be added as a project dependency.

    npm install axios

    import axios from 'axios';

    const response = await axios.get('/api/surveys');
    const surveys = response.data;

    await axios.post('/api/surveys', {
      name: enteredName,
      rating: chosenRating
    });

### Fetch vs Axios

| Fetch | Axios |
|---|---|
| Built into modern browsers. | Third-party package. |
| Uses response.json() to parse JSON. | Automatically parses JSON response data in common cases. |
| Must check response.ok for HTTP error statuses. | Rejects the request promise for non-2xx responses by default. |
| JSON request bodies generally need JSON.stringify() and Content-Type. | Object request data is commonly serialized to JSON automatically. |
| No extra dependency is required in modern browsers. | Adds a package dependency. |

Both use Promises and support async/await. Choose based on project requirements and existing conventions.
