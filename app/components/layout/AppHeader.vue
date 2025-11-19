<script setup></script>

<template>
  <header class="header">
    <div class="header__container">
      <div class="header__inner">
        <div class="header__actions">
          <a
            class="header__action"
            href="https://wa.me/31612345678"
            target="_blank"
          >
            <i class="icon-whatsapp"></i>
          </a>
        </div>
        <div class="header__logo">
          <img src="@/assets/images/suikerspin-logo-white.svg" alt="Logo" />
        </div>
        <HamburgerNav />
      </div>
    </div>
  </header>
</template>

<style lang="scss" scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;

  &__container {
    max-width: 1400px;
    margin: 0 auto;
  }

  &__inner {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    padding: 1em;
  }

  &__actions {
    display: flex;
    align-items: center;
    justify-content: flex-start;
  }

  &__action {
    display: flex;
    align-items: center;
    justify-content: center;

    background: var(--off-white);
    border-radius: 50%;
    transition: background-color 0.3s ease;

    font-size: 1.5rem;
    line-height: 100%;

    width: 3.125rem;
    height: 3.125rem;

    color: var(--accent-bordeaux);

    will-change: transform;
    transition: transform 0.3s ease;

    &:hover {
      transform: scale(1.05);
      transform-origin: center;
      transition: transform 0.3s ease;
    }
  }
}
</style>
