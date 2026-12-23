<template>
  <div class="top-bar-wrapper">
    <div class="top-bar">
      <div class="nav-bar">
        <SearchBar />
        <SortBySelector />
        <CategoryFilter />
        <RarityFilter />
      </div>
    </div>
  </div>
</template>

<script>
import SearchBar from "./NavBar/SearchBar.vue";
import SortBySelector from "./NavBar/SortBySelector.vue";
import CategoryFilter from "./NavBar/CategoryFilter.vue";
import RarityFilter from "./NavBar/RarityFilter.vue";

export default {
  name: "TopBar",
  components: {
    SearchBar,
    SortBySelector,
    CategoryFilter,
    RarityFilter,
  },
};
</script>

<style>
.top-bar-wrapper {
  --top-bar-height: 60px;
  --top-bar-background-colour: #333333;
  flex-shrink: 0;
  position: relative;
  z-index: 200;
}

.top-bar {
  min-height: var(--top-bar-height);
  background: var(--top-bar-background-colour);
  margin: 0px;
  display: flex;
  flex-flow: row wrap;

  width: 100%;
}

.nav-bar {
  margin: auto;
  display: flex;
  flex-flow: row wrap;
}
</style>
