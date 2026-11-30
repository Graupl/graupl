<script setup>
import {
  computed,
  onBeforeUnmount,
  onMounted,
  ref,
  useTemplateRef,
  watch,
} from "vue";
import { useData, withBase } from "vitepress";
import { isActive } from "vitepress/dist/client/shared.js";
import DisclosureMenu from "accessible-menu/disclosure-menu";
import Treeview from "accessible-menu/treeview";
import NavigationShelf from "@graupl/navigation-shelf/navigation-shelf";
import VPNavBarSearch from "vitepress/dist/client/theme-default/components/VPNavBarSearch.vue";
import compactLogo from "../../../logo.png";
import PageOutline from "./PageOutline.vue";
import "vitepress/dist/client/theme-default/styles/vars.css";
import "vitepress/dist/client/theme-default/styles/icons.css";
const { isDark, page, site } = useData();
const { nav, sidebar, socialLinks } = site.value.themeConfig || {};
const appearanceReady = ref(false);
const darkModeEnabled = computed(() => appearanceReady.value && isDark.value);
const outlineHeaders = computed(() =>
  page.value.frontmatter.layout === "home" ||
  page.value.frontmatter.outline === false
    ? []
    : page.value.headers
);
const currentPage = computed(() =>
  page.value.isNotFound ? null : page.value.relativePath
);
const mainNav = useTemplateRef("mainNav");
const socialNav = useTemplateRef("socialNav");
const sidebarNav = useTemplateRef("sidebarNav");
const navigationShelf = useTemplateRef("navigationShelf");
const shelfLockToggle = useTemplateRef("shelfLockToggle");
const shelfHoverToggle = useTemplateRef("shelfHoverToggle");
const shelfSideToggle = useTemplateRef("shelfSideToggle");
const shelfToggle = useTemplateRef("shelfToggle");
const menus = [];
let sidebarTree;

function matchesCurrentPage(link, asRegex = false) {
  return (
    currentPage.value !== null && isActive(currentPage.value, link, asRegex)
  );
}

function currentNavState(item) {
  if (matchesCurrentPage(item.link)) return "page";
  if (matchesCurrentPage(item.activeMatch, true)) return "true";
  return undefined;
}

function revealCurrentPage() {
  if (!sidebarTree) return;

  const groups = sidebarTree.elements.submenuToggles;
  const currentGroup = groups.find(({ elements }) =>
    elements.controlledMenu.dom.menu.querySelector('[aria-current="page"]')
  );
  if (!currentGroup || currentGroup.isExpanded) return;

  // Opening another group should preserve where the tree handles keyboard input.
  const focusedMenu =
    groups
      .map(({ elements }) => elements.controlledMenu)
      .find(({ focusState }) => focusState === "self") ?? sidebarTree;
  const { focusState } = focusedMenu;
  currentGroup.preview({ transition: false });
  focusedMenu.focusState = focusState;
}

watch(currentPage, revealCurrentPage, { flush: "post" });

onMounted(() => {
  appearanceReady.value = true;

  const mainMenu = mainNav.value.querySelector(".menu");

  menus.push(
    new DisclosureMenu({
      menuElement: mainMenu,
      controllerElement: mainNav.value.querySelector(".navigation-toggle"),
      containerElement: mainMenu,
      optionalKeySupport: true,
    })
  );
  menus.push(
    new DisclosureMenu({
      menuElement: socialNav.value.querySelector(".menu"),
      optionalKeySupport: true,
    })
  );
  sidebarTree = new Treeview({
    menuElement: sidebarNav.value.querySelector(".menu"),
    submenuTogglesSelector: "button",
  });
  menus.push(sidebarTree);
  revealCurrentPage();

  new NavigationShelf({
    shelfElement: navigationShelf.value,
    controllerElement: shelfToggle.value,
    lockControllerElement: shelfLockToggle.value,
    hoverControllerElement: shelfHoverToggle.value,
    sideControllerElement: shelfSideToggle.value,
    locked: true,
    initialize: true,
  });
});

onBeforeUnmount(() => menus.forEach((menu) => menu.dispose()));
</script>

<template>
  <div class="position-relative min-h-full-screen pb-8">
    <!-- Let the browser move focus to the fragment target. -->
    <a
      href="#main-content"
      class="docs-skip-link button visually-hidden focusable vp-raw"
      >Skip to content</a
    >
    <div class="container topbar shelf-aware">
      <div
        class="display-flex flex-wrap align-items-center justify-content-end g-2 md:g-4"
      >
        <div
          class="docs-navigation-shelf navigation-shelf dark-mode bg-secondary-100 text-secondary-900"
          ref="navigationShelf"
        >
          <div class="navigation-shelf-header"></div>
          <div class="navigation-shelf-content w-shelf-open">
            <nav
              class="navigation"
              id="sidebar"
              ref="sidebarNav"
              aria-label="Page navigation"
            >
              <ul class="menu" aria-label="Page navigation">
                <li v-for="item in sidebar" :key="item.text" class="menu-item">
                  <button class="menu-link submenu-toggle">
                    {{ item.text }}
                  </button>
                  <ul class="submenu pl-5">
                    <li
                      v-for="subItem in item.items"
                      :key="subItem.text"
                      class="menu-item"
                    >
                      <a
                        :href="subItem.link"
                        class="menu-link"
                        :aria-current="
                          matchesCurrentPage(subItem.link) ? 'page' : undefined
                        "
                      >
                        {{ subItem.text }}
                      </a>
                    </li>
                  </ul>
                </li>
              </ul>
            </nav>
          </div>
          <div
            class="navigation-shelf-footer w-shelf-open display-flex flex-wrap"
          >
            <button
              class="navigation-shelf-lock-toggle w-min-content mr-auto"
              aria-label="Toggle shelf lock"
              ref="shelfLockToggle"
            ></button>
            <button
              class="navigation-shelf-hover-toggle w-min-content"
              aria-label="Toggle shelf hover"
              ref="shelfHoverToggle"
            ></button>
            <button
              class="navigation-shelf-side-toggle w-min-content"
              aria-label="Toggle side"
              ref="shelfSideToggle"
            ></button>
          </div>
        </div>
        <a href="/" class="docs-logo flex-grow display-flex align-items-center">
          <picture class="display-flex">
            <source
              media="(min-width: 1280px)"
              srcset="/logo.svg"
              width="2930"
              height="1266"
            />
            <img
              :src="compactLogo"
              alt="Graupl Logo"
              class="h-auto"
              width="1000"
              height="1000"
            />
          </picture>
        </a>
        <div class="display-flex flex-wrap justify-content-end g-2 md:g-4">
          <VPNavBarSearch />
          <nav
            class="navigation"
            id="main"
            ref="mainNav"
            aria-label="Main navigation"
          >
            <button
              type="button"
              class="navigation-toggle icon-after dropdown-arrow"
              aria-label="Toggle main navigation"
            ></button>
            <ul class="menu md:mbs-3 md:mbe-3 g-2">
              <li v-for="item in nav" :key="item.text" class="menu-item">
                <a
                  v-if="item.link"
                  :href="item.link"
                  class="menu-link"
                  :aria-current="currentNavState(item)"
                  >{{ item.text }}</a
                >
                <template v-else>
                  <button
                    class="menu-link submenu-toggle min-w-max-content icon-after dropdown-arrow"
                  >
                    {{ item.text }}
                  </button>
                  <ul class="submenu">
                    <li
                      v-for="subItem in item.items"
                      :key="subItem.text"
                      class="menu-item"
                    >
                      <a :href="subItem.link" class="menu-link">
                        {{ subItem.text }}
                      </a>
                    </li>
                  </ul>
                </template>
              </li>
            </ul>
          </nav>
          <nav
            class="flex-no-shrink"
            id="social"
            aria-label="Social links"
            ref="socialNav"
          >
            <ul class="menu mbs-3 mbe-3 g-2">
              <li
                v-for="item in socialLinks"
                :key="item.link"
                class="menu-item"
              >
                <a
                  :href="item.link"
                  :aria-label="item.icon"
                  :class="`menu-link icon-after ${item.icon}`"
                >
                </a>
              </li>
            </ul>
          </nav>
          <button
            type="button"
            class="button appearance-toggle flex-no-shrink mbs-3 mbe-3"
            role="switch"
            aria-label="Dark mode"
            :aria-checked="darkModeEnabled"
            :disabled="!appearanceReady"
            @click="isDark = !isDark"
          >
            <span
              :class="darkModeEnabled ? 'vpi-moon' : 'vpi-sun'"
              aria-hidden="true"
            ></span>
          </button>
          <button
            class="button navigation-shelf-toggle navigation-toggle icon-before nav-toggle"
            aria-label="Toggle sidebar"
            ref="shelfToggle"
          ></button>
        </div>
      </div>
    </div>
    <!-- Navigation Shelf keeps its classes on this wrapper across route changes. -->
    <div class="shelf-aware">
      <div
        class="container docs-content-container isolation-isolate"
        :class="{
          'sidebars-right': outlineHeaders.length,
          'container-area-demo': page.frontmatter?.highlightContainerAreas,
        }"
      >
        <template v-if="page.frontmatter?.highlightContainerAreas">
          <div
            class="container-area-highlight full-width area-full-width"
            aria-hidden="true"
          ></div>
          <div
            class="container-area-highlight feature area-feature"
            aria-hidden="true"
          ></div>
          <div
            class="container-area-highlight breakout area-breakout"
            aria-hidden="true"
          ></div>
          <div
            class="container-area-highlight area-content"
            aria-hidden="true"
          ></div>
        </template>
        <main
          v-if="page.isNotFound"
          id="main-content"
          tabindex="-1"
          class="content text-center py-8"
        >
          <h1>404 · Page not found</h1>
          <p>The page may have moved or the address may be incorrect.</p>
          <a :href="withBase('/')" class="button primary"
            >Go to the home page</a
          >
        </main>
        <main
          v-else-if="page.frontmatter?.layout === 'home'"
          id="main-content"
          tabindex="-1"
          class="display-flex flex-col g-5"
        >
          <template v-if="page.frontmatter?.hero">
            <div>
              <h1 class="mb-0">{{ page.frontmatter.hero.name }}</h1>
              <p class="text-2xl text-primary-800">
                {{ page.frontmatter.hero.tagline }}
              </p>
            </div>
            <div
              v-if="page.frontmatter.hero.actions"
              class="display-flex flex-wrap g-4"
            >
              <a
                v-for="action in page.frontmatter.hero.actions"
                :key="`action-${action.text.toLowerCase().replace(' ', '-')}`"
                :href="action.link"
                :class="`button ${action.theme}`"
                >{{ action.text }}</a
              >
            </div>
          </template>
          <ul
            v-if="page.frontmatter?.features?.length"
            class="home-features columns list-style-none m-0 p-0"
            role="list"
          >
            <li
              v-for="feature in page.frontmatter.features"
              :key="feature.title"
              class="card"
            >
              <div class="card-content">
                <div class="card-header">
                  <h2 class="card-title">{{ feature.title }}</h2>
                </div>
                <div class="card-body">
                  <p>{{ feature.description }}</p>
                </div>
              </div>
            </li>
          </ul>
        </main>
        <template v-else>
          <PageOutline
            v-if="outlineHeaders.length"
            :key="page.relativePath"
            :headers="outlineHeaders"
          />
          <Content as="main" id="main-content" tabindex="-1" class="content" />
        </template>
      </div>
    </div>
  </div>
</template>
