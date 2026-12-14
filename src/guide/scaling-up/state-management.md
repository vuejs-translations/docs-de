# Zustandsverwaltung {#state-management}

## Was ist Zustandsverwaltung? {#what-is-state-management}

Technisch gesehen „verwaltet“ jede Vue-Komponenteninstanz bereits ihren eigenen reaktiven Zustand. Nehmen wir als Beispiel eine einfache Zählerkomponente:

<div class="composition-api">

```vue
<script setup>
import { ref } from 'vue'

// state
const count = ref(0)

// actions
function increment() {
  count.value++
}
</script>

<!-- view -->
<template>{{ count }}</template>
```

</div>
<div class="options-api">

```vue
<script>
export default {
  // state
  data() {
    return {
      count: 0
    }
  },
  // actions
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>

<!-- view -->
<template>{{ count }}</template>
```

</div>

Es handelt sich um eine eigenständige Einheit, die aus folgenden Teilen besteht:

- Der **Zustand**, die Quelle der Wahrheit, die unsere App antreibt;
- Die **Ansicht**, eine deklarative Abbildung des **Zustands**;
- Die **Aktionen**, also die möglichen Arten, wie sich der Zustand als Reaktion auf Benutzereingaben aus der **Ansicht** ändern könnte.

Dies ist eine einfache Darstellung des Konzepts des „einseitigen Datenflusses“:

<p style="text-align: center">
  <img alt="state flow diagram" src="./images/state-flow.png" width="252px" style="margin: 40px auto">
</p>

Diese Einfachheit bröckelt jedoch, wenn wir es mit **mehreren Komponenten zu tun haben, die sich einen gemeinsamen Zustand teilen**:

1. Mehrere Ansichten können von demselben Zustandswert abhängen.
2. Aktionen aus verschiedenen Ansichten müssen möglicherweise denselben Zustand ändern.

Im ersten Fall besteht eine mögliche Abhilfe darin, den gemeinsam genutzten Zustand auf eine übergeordnete Komponente zu „heben“ und ihn dann als Props weiterzugeben. In Komponentenbäumen mit tiefen Hierarchien wird dies jedoch schnell mühsam, was zu einem weiteren Problem führt, das als [Prop Drilling](/guide/components/provide-inject#prop-drilling) bekannt ist.

Im zweiten Fall greifen wir oft auf Lösungen zurück, wie beispielsweise den Zugriff auf direkte über- und untergeordnete Instanzen über Template-Referenzen oder den Versuch, mehrere Kopien des Zustands über ausgelöste Ereignisse zu ändern und zu synchronisieren. Beide Muster sind anfällig und führen schnell zu nicht wartbarem Code.

Eine einfachere und übersichtlichere Lösung besteht darin, den gemeinsam genutzten Zustand aus den Komponenten herauszulösen und ihn in einem globalen Singleton zu verwalten. Dadurch wird unser Komponentenbaum zu einer großen „Ansicht“, und jede Komponente kann auf den Zustand zugreifen oder Aktionen auslösen, ganz gleich, wo sie sich im Baum befindet!

## Einfache Zustandsverwaltung mit der Reactivity-API {#simple-state-management-with-reactivity-api}

<div class="options-api">

In der Options-API werden reaktive Daten mithilfe der Option `data()` deklariert. Intern wird das von `data()` zurückgegebene Objekt über die Funktion [`reactive()`](/api/reactivity-core#reactive) reaktiv gemacht, die auch als öffentliche API verfügbar ist.

</div>

Wenn Sie einen Zustand haben, der von mehreren Instanzen gemeinsam genutzt werden soll, können Sie mit [`reactive()`](/api/reactivity-core#reactive) ein reaktives Objekt erstellen und dieses anschließend in mehrere Komponenten importieren:

```js
// store.js
import { reactive } from 'vue'

export const store = reactive({
  count: 0
})
```

<div class="composition-api">

```vue
<!-- ComponentA.vue -->
<script setup>
import { store } from './store.js'
</script>

<template>From A: {{ store.count }}</template>
```

```vue
<!-- ComponentB.vue -->
<script setup>
import { store } from './store.js'
</script>

<template>From B: {{ store.count }}</template>
```

</div>
<div class="options-api">

```vue
<!-- ComponentA.vue -->
<script>
import { store } from './store.js'

export default {
  data() {
    return {
      store
    }
  }
}
</script>

<template>From A: {{ store.count }}</template>
```

```vue
<!-- ComponentB.vue -->
<script>
import { store } from './store.js'

export default {
  data() {
    return {
      store
    }
  }
}
</script>

<template>From B: {{ store.count }}</template>
```

</div>

Sobald nun das `store`-Objekt geändert wird, aktualisieren sowohl `<ComponentA>` als auch `<ComponentB>` automatisch ihre Ansichten – wir haben nun eine einzige Quelle der Wahrheit.

Das bedeutet jedoch auch, dass jede Komponente, die `store` importiert, dieses nach Belieben verändern kann:

```vue-html{2}
<template>
  <button @click="store.count++">
    From B: {{ store.count }}
  </button>
</template>
```

Das funktioniert zwar in einfachen Fällen, doch ein globaler Zustand, der von jeder beliebigen Komponente willkürlich verändert werden kann, lässt sich auf lange Sicht nur schwer warten. Um sicherzustellen, dass die Logik zur Änderung des Zustands ebenso zentralisiert ist wie der Zustand selbst, empfiehlt es sich, Methoden im Store zu definieren, deren Namen die Absicht der Aktionen zum Ausdruck bringen:

```js{6-8}
// store.js
import { reactive } from 'vue'

export const store = reactive({
  count: 0,
  increment() {
    this.count++
  }
})
```

```vue-html{2}
<template>
  <button @click="store.increment()">
    From B: {{ store.count }}
  </button>
</template>
```

<div class="composition-api">

[Probier es im Playground aus](https://play.vuejs.org/#eNrNkk1uwyAQha8yYpNEiUzXllPVrtRTeJNSqtLGgGBsVbK4ewdwnT9FWWSTFczwmPc+xMhqa4uhl6xklRdOWQQvsbfPrVadNQ7h1dCqpcYaPp3pYFHwQyteXVxKm0tpM0krnm3IgAqUnd3vUFIFUB1Z8bNOkzoVny+wDTuNcZ1gBI/GSQhzqlQX3/5Gng81pA1t33tEo+FF7JX42bYsT1BaONlRguWqZZMU4C261CWMk3EhTK8RQphm8Twse/BscoUsvdqDkTX3kP3nI6aZwcmdQDUcMPJPabX8TQphtCf0RLqd1csxuqQAJTxtYnEUGtIpAH4pn1Ou17FDScOKhT+QNAVM)

</div>
<div class="options-api">

[Probier es im Playground aus](https://play.vuejs.org/#eNrdU8FqhDAU/JVHLruyi+lZ3FIt9Cu82JilaTWR5CkF8d8bE5O1u1so9FYQzAyTvJnRTKTo+3QcOMlIbpgWPT5WUnS90gjPyr4ll1jAWasOdim9UMum3a20vJWWqxSgkvzTyRt+rocWYVpYFoQm8wRsJh+viHLBcyXtk9No2ALkXd/WyC0CyDfW6RVTOiancQM5ku+x7nUxgUGlOcwxn8Ppu7HJ7udqaqz3SYikOQ5aBgT+OA9slt9kasToFnb5OiAqCU+sFezjVBHvRUimeWdT7JOKrFKAl8VvYatdI6RMDRJhdlPtWdQf5mdQP+SHdtyX/IftlH9pJyS1vcQ2NK8ZivFSiL8BsQmmpMG1s1NU79frYA1k8OD+/I3pUA6+CeNdHg6hmoTMX9pPSnk=)

</div>

:::tip
Beachten Sie, dass der Klick-Handler `store.increment()` mit Klammern verwendet – dies ist notwendig, um die Methode mit dem richtigen `this`-Kontext aufzurufen, da es sich nicht um eine Komponentenmethode handelt.
:::

Obwohl wir hier ein einzelnes reaktives Objekt als Speicher verwenden, kannst du auch reaktiven Zustand gemeinsam nutzen, der mit anderen [Reactivity-APIs](/api/reactivity-core) wie `ref()` oder `computed()` erstellt wurde, oder sogar globalen Zustand aus einem [Composable](/guide/reusability/composables) zurückgeben:

```js
import { ref } from 'vue'

// global state, created in module scope
const globalCount = ref(1)

export function useCount() {
  // local state, created per-component
  const localCount = ref(1)

  return {
    globalCount,
    localCount
  }
}
```

Die Tatsache, dass das Reaktivitätssystem von Vue vom Komponentenmodell entkoppelt ist, macht es äußerst flexibel.

## SSR Considerations {#ssr-considerations}

If you are building an application that leverages [Server-Side Rendering (SSR)](./ssr), the above pattern can lead to issues due to the store being a singleton shared across multiple requests. This is discussed in [more details](./ssr#cross-request-state-pollution) in the SSR guide.

## Pinia {#pinia}

While our hand-rolled state management solution will suffice in simple scenarios, there are many more things to consider in large-scale production applications:

- Stronger conventions for team collaboration
- Integrating with the Vue DevTools, including timeline, in-component inspection, and time-travel debugging
- Hot Module Replacement
- Server-Side Rendering support

[Pinia](https://pinia.vuejs.org) is a state management library that implements all of the above. It is maintained by the Vue core team, and works with both Vue 2 and Vue 3.

Existing users may be familiar with [Vuex](https://vuex.vuejs.org/), the previous official state management library for Vue. With Pinia serving the same role in the ecosystem, Vuex is now in maintenance mode. It still works, but will no longer receive new features. It is recommended to use Pinia for new applications.

Pinia started out as an exploration of what the next iteration of Vuex could look like, incorporating many ideas from core team discussions for Vuex 5. Eventually, we realized that Pinia already implements most of what we wanted in Vuex 5, and decided to make it the new recommendation instead.

Compared to Vuex, Pinia provides a simpler API with less ceremony, offers Composition-API-style APIs, and most importantly, has solid type inference support when used with TypeScript.
