<script setup>
const menuOpen = ref(false);
const activeSection = ref("Home");

const hamburgerNav = ref(null);
const toggle = ref(null);
const hamburgerNavMenu = ref(null);
const hamburgerNavWrapper = ref(null);
// const hamburgerNavUl = ref(null);
const hamburgerNavMenuP = ref(null);

const { gsap } = useGsap();

const toggleHamburgerNav = () => {
  if (!menuOpen.value) {
    menuOpen.value = true;

    return;
  }

  menuOpen.value = false;
};
</script>

<template>
  <nav class="navigation">
    <div
      ref="hamburgerNav"
      class="hamburger-nav"
      :data-navigation-status="menuOpen"
    >
      <button
        ref="toggle"
        class="hamburger-nav__toggle"
        @click="menuOpen = !menuOpen"
      >
        <span class="hamburger-nav__toggle-bar"></span>
        <span class="hamburger-nav__toggle-bar"></span>
      </button>

      <div ref="hamburgerNavMenu" class="hamburger-nav__menu">
        <div ref="hamburgerNavWrapper" class="hamburger-nav__wrapper">
          <a
            @click="menuOpen = !menuOpen"
            href="javascript:;"
            title="Toggle menu"
            class="invisible-menu-toggle"
          ></a>
          <p ref="hamburgerNavMenuP" class="hamburger-nav__menu-p">
            {{ activeSection }}
          </p>
          <ul ref="hamburgerNavUl" class="hamburger-nav__ul">
            <li><a href="#">Home</a></li>
            <li><a href="#">Diensten</a></li>
            <li><a href="#">Werk</a></li>
            <li><a href="#">Proces</a></li>
            <li><a href="#">Over</a></li>
            <li><a href="#">Blog</a></li>
          </ul>
        </div>
      </div>
    </div>
  </nav>
</template>

<style lang="scss">
.navigation {
  position: relative;
  height: 100%;

  --speed: 0.4s;
  --bezier: cubic-bezier(0.78, 0, 0.22, 1);
}

.hamburger-nav {
  position: absolute;
  top: 50%;
  right: 0;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  transform: translate(0, -50%);

  .invisible-menu-toggle {
    pointer-events: all;
    cursor: pointer;

    position: absolute;
    z-index: 2;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;

    display: flex;
  }

  [data-navigation-status="true"] .invisible-menu-toggle {
    pointer-events: none;
  }

  &__wrapper {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;

    background: var(--off-white);
    border-radius: 3.125rem;

    width: fit-content;
    height: 3.125rem;
    padding-inline: 1.5rem;
  }

  &__menu-p {
    opacity: 1;
    translate: 0 0;
    height: 200px;
    width: 200px;
    max-width: fit-content;
    max-height: fit-content;
    transition:
      all 0.3s var(--bezier) 0.4s,
      width 0.2s var(--bezier) 0.1s;
  }

  &__ul {
    opacity: 0;
    visibility: hidden;
    pointer-events: none;

    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 1.5rem;

    pointer-events: all;
    cursor: pointer;

    max-width: fit-content;
    transform: scale(0, 0);
    overflow: hidden;

    width: 0;
    height: 3.125rem;
    border-radius: 3.125rem;

    background: var(--off-white);
    color: var(--accent-bordeaux);

    transition:
      all var(--speed) var(--bezier),
      opacity 0.5s var(--bezier) 0.1s;
    transform-origin: right;
  }

  &__toggle {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    margin-right: -0.25rem;

    pointer-events: all;
    cursor: pointer;

    width: 3.125rem;
    height: 3.125rem;
    border-radius: 50%;

    background: var(--off-white);
  }

  &__toggle-bar {
    width: 1.5rem;
    height: 0.125rem;
    border-radius: 5px;
    background-color: var(--accent-bordeaux);
    translate: 0 -2px;
    transition: all var(--speed) ease;

    &:nth-child(2) {
      translate: 0 2px;
    }
  }

  [data-navigation-status="true"] &__menu-p {
    opacity: 0;
    visibility: hidden;
    height: 0;
    width: 0;
    translate: 0 10px;
    transition:
      all var(--speed),
      width 0.2s;
  }

  [data-navigation-status="true"] &__ul {
    transform: scale(1, 1);
    opacity: 1;
    visibility: visible;
    pointer-events: all;
    width: 500px;
    max-width: fit-content;
    pointer-events: all;
    transition: all var(--speed) var(--bezier);
  }

  [data-navigation-status="true"] &__toggle-bar {
    transform-origin: center;
    rotate: 45deg;
    translate: 0 1px;

    transition: all var(--speed) var(--bezier);

    &:nth-child(2) {
      translate: 0 -1px;
      rotate: -45deg;
    }
  }
}

[data-navigation-status="false"] :hover {
  .hamburger-nav__toggle-bar {
    translate: 0 4px;

    &:nth-child(2) {
      translate: 0 -4px;
    }
  }
}
</style>
