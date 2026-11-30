<script setup>
import {
  computed,
  nextTick,
  onBeforeUnmount,
  onMounted,
  ref,
  useTemplateRef,
} from "vue";
import { getScrollOffset, onContentUpdated } from "vitepress";
import Disclosure from "@graupl/core/disclosure";

const props = defineProps({
  headers: { type: Array, required: true },
});

const outline = useTemplateRef("outline");
const heading = useTemplateRef("heading");
const toggle = useTemplateRef("toggle");
const panel = useTemplateRef("panel");
const currentSection = ref("");
const sections = computed(() =>
  props.headers.flatMap((header) => [header, ...header.children])
);

let disclosure;
let scrollFrame = 0;

function moveFocusAfterResize(destination, ...sources) {
  if (!sources.some((source) => source.contains(document.activeElement)))
    return;

  // Let Disclosure finish updating the panel and trigger before moving focus.
  nextTick(() => {
    if (destination.isConnected) destination.focus();
  });
}

function queueCurrentSection() {
  if (!disclosure?.isInitialized || scrollFrame) return;

  scrollFrame = requestAnimationFrame(() => {
    scrollFrame = 0;
    const offset = getScrollOffset() + 4;
    let slug = "";

    for (const section of sections.value) {
      const target = document.getElementById(section.slug);
      if (target?.getBoundingClientRect().top <= offset) slug = section.slug;
    }

    if (
      window.scrollY > 0 &&
      Math.ceil(window.scrollY + window.innerHeight) >=
        document.documentElement.scrollHeight
    ) {
      slug = sections.value.at(-1)?.slug ?? "";
    }

    currentSection.value = slug;
  });
}

function focusSection(event, slug) {
  if (
    event.button ||
    event.altKey ||
    event.ctrlKey ||
    event.metaKey ||
    event.shiftKey
  ) {
    return;
  }

  document.getElementById(slug)?.focus({ preventScroll: true });
}

onMounted(() => {
  const desktopWidth = getComputedStyle(outline.value)
    .getPropertyValue("--docs-outline-desktop-width")
    .trim();

  disclosure = new Disclosure({
    disclosureElement: panel.value,
    controllerElement: toggle.value,
    mediaQuery: `(min-width: ${desktopWidth})`,
    expandInsideBreakpoint: true,
    lockInsideBreakpoint: true,
    unlockOutsideBreakpoint: true,
    collapseOutsideBreakpoint: true,
    transitionClass: "",
    initialize: true,
  });

  window.addEventListener("scroll", queueCurrentSection, { passive: true });
  window.addEventListener("resize", queueCurrentSection);
  window.addEventListener("hashchange", queueCurrentSection);
  queueCurrentSection();
});

onContentUpdated(queueCurrentSection);

onBeforeUnmount(() => {
  window.removeEventListener("scroll", queueCurrentSection);
  window.removeEventListener("resize", queueCurrentSection);
  window.removeEventListener("hashchange", queueCurrentSection);
  cancelAnimationFrame(scrollFrame);
  disclosure?.dispose();
  disclosure = undefined;
});
</script>

<template>
  <div ref="outline" class="sidebar page-outline">
    <nav class="page-outline-nav" aria-label="On this page">
      <h2
        ref="heading"
        tabindex="-1"
        class="page-outline-heading text-base mbs-0 z-1"
      >
        On this page
      </h2>
      <button
        ref="toggle"
        type="button"
        class="button disclosure-toggle icon-after dropdown-arrow"
        data-graupl-disclosure-target="page-outline-links"
        aria-controls="page-outline-links"
        aria-expanded="false"
        disabled
      >
        On this page
      </button>
      <div
        id="page-outline-links"
        ref="panel"
        class="disclosure hide"
        @grauplDisclosurePrelock.self="moveFocusAfterResize(heading, toggle)"
        @grauplDisclosurePreunlock.self="
          moveFocusAfterResize(toggle, heading, panel)
        "
        @grauplDisclosureExpand.self="queueCurrentSection"
        @grauplDisclosureCollapse.self="queueCurrentSection"
      >
        <div class="disclosure-content" inert>
          <ul class="page-outline-links list-style-none p-0 m-0">
            <li v-for="header in headers" :key="header.slug">
              <a
                :href="header.link"
                :aria-current="
                  currentSection === header.slug ? 'location' : undefined
                "
                @click="focusSection($event, header.slug)"
                >{{ header.title }}</a
              >
              <ul v-if="header.children.length" class="list-style-none m-0">
                <li v-for="child in header.children" :key="child.slug">
                  <a
                    :href="child.link"
                    :aria-current="
                      currentSection === child.slug ? 'location' : undefined
                    "
                    @click="focusSection($event, child.slug)"
                    >{{ child.title }}</a
                  >
                </li>
              </ul>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </div>
</template>
