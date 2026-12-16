<template>
  <div class="logo-container">
    <img src="/logo.webp" alt="logo" />
    <p>Zorlyn</p>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "ZorlynLogo",
});
</script>

<style lang="scss" scoped>
@use "sass:map";
@use "~/assets/scss/main.scss";
.logo-container {
  height: 100%;
  max-height: 100px;
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 10px;
  img {
    height: 30px;
    width: 30px;
  }
  p {
    font-size: 28px;
    font-family: "Roboto";
    font-weight: bold;
  }
}
</style>
