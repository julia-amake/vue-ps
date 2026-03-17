<script setup>
const { variant = 'primary' } = defineProps({ variant: String });
</script>

<template>
  <button type="button" :class="['btn', `btn--${variant}`]">
    <slot />
  </button>
</template>

<style scoped lang="scss">
.btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-width: 14em;
  padding: 0.67em;
  font-family: inherit;
  font-size: 2.4rem;
  line-height: 1.5;
  border: none;
  border-radius: 4.2em;
  outline: none;
  cursor: pointer;
  transition: background 0.2s ease-in-out;

  &:hover {
    background: rgba(0, 111, 203, 1);
  }

  &--primary {
    background: rgba(0, 139, 254, 1);
  }

  &--dangerous {
    background: rgba(208, 3, 3, 1);
  }
}
</style>
