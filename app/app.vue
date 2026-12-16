<template>
  <div class="app">
    <header class="header">
      <Logo />
      <div class="nav-bar">
        <NuxtLink
          to="/"
          active-class="active"
          exact-active-class="exact-active"
        >
          Inicio
        </NuxtLink>
        <NuxtLink
          to="/live"
          active-class="active"
          exact-active-class="exact-active"
        >
          Em direto
        </NuxtLink>
        <NuxtLink
          to="/channel"
          active-class="active"
          exact-active-class="exact-active"
        >
          Canal
        </NuxtLink>
      </div>

      <div class="search">
        <input type="text" />
      </div>

      <div class="action-bar">
        <NuxtLink class="btn btn-primary" to="/login">Entrar</NuxtLink>
        <NuxtLink class="btn btn-secondary" to="/register"
          >Criar conta</NuxtLink
        >

        <button @click="toggleTheme">
          {{ isDark ? "Light mode" : "Dark mode" }}
        </button>
      </div>
    </header>
    <NuxtPage />
  </div>
</template>

<script>
import Logo from "~/components/molecules/Logo.vue";
import { defineComponent, computed } from "vue";

export default defineComponent({
  setup() {
    const isDark = ref(true);
    useHead({
      bodyAttrs: {
        class: computed(() => (isDark.value ? "dark" : "light")),
      },
    });
    const toggleTheme = () => {
      isDark.value = !isDark.value;
    };

    return {
      isDark,
      toggleTheme,
    };
  },
  components: {
    Logo,
  },
});
</script>

<style lang="scss">
@use "sass:map";
@use "~/assets/scss/main.scss";

.header {
  height: 60px;
  width: 100%;
  background-color: transparent;
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 10px;
}
.nav-bar {
  display: flex;
  gap: 16px;
  font-weight: 500;
}

.search {
  flex: 1;
  min-width: 0;
  display: flex;
  justify-content: center;
  input {
    width: 100%;
    max-width: 420px;
  }
  input,
  textarea {
    border-radius: 8px;
    padding: 9px 12px;
    width: 100%;
    min-width: 0;
    &:focus-visible {
      outline: 2px solid map.get($gen, accent);
      outline-offset: 2px;
    }
  }
}
.action-bar {
  display: flex;
  flex-direction: row;
  gap: 10px;

  .toggle-mode {
    height: 40px;
    width: 40px;
  }
}
</style>
