<template>
  <div class="category-filter">
    <multiselect
      class="filter-select"
      placeholder="Filter By Category"
      v-model="filterByCategory"
      :options="categoryOptions"
      :searchable="true"
      :multiple="true"
      :close-on-select="false"
      :preserve-search="false"
      :preselect-first="false"
      :showNoResults="false"
      label="name"
      track-by="code"
    >
    </multiselect>
  </div>
</template>

<script>
import { mapMutations } from "vuex";
import { Multiselect } from "vue-multiselect";
import { Category } from "../../data/constants";
import { bus } from "../../main";

const clear = {
  name: "Clear All",
  code: Symbol("Clear All"),
};
const rarities = [clear].concat(
  Object.values(Category).map((category) => {
    return {
      name: category,
      code: category,
    };
  }),
);

export default {
  name: "CategoryFilter",
  components: { Multiselect },
  data() {
    return {
      filterByCategory: null,
      categoryOptions: rarities,
    };
  },
  created() {
    this.handleFilterCategory = (filter) => {
      this.filterByCategory = [
        {
          name: filter,
          code: filter,
        },
      ];
    };
    bus.$on("filterCategory", this.handleFilterCategory);
  },
  beforeDestroy() {
    bus.$off("filterCategory", this.handleFilterCategory);
  },
  methods: {
    ...mapMutations(["setFilterByState"]),
    clearAll() {
      this.filterByCategory = null;
      this.setFilterByState({ category: [] });
    },
  },
  watch: {
    filterByCategory(selected) {
      if (!selected || selected.includes(clear)) {
        this.clearAll();
      } else {
        const filter = selected.map((item) => item.code);
        this.setFilterByState({ category: filter });
      }
    },
  },
};
</script>

<style>
.category-filter {
  --category-filter-height: 20px;
  --category-filter-select-text-size: 100%;
  --category-filter-label-size: 100%;
  --category-filter-width: 150px;
  --category-pill-width: 70%;
  --category-pill-text-size: 70%;
}

.category-filter {
  margin-left: 20px;
  border-radius: 10px;

  background: white;
  overflow: hidden;
  display: grid;
}

.category-filter .multiselect {
  margin-top: 10px;
  margin-left: 10px;
  padding-left: 5px;
  padding-top: 1px;
  border-radius: 10px;

  width: var(--category-filter-width);
  height: var(--category-filter-height);

  font-size: var(--category-filter-select-text-size);
  color: #757575;

  display: inline;
  overflow: scroll;
}

.category-filter .multiselect::-webkit-scrollbar {
  display: none;
}

.category-filter .multiselect__input {
  position: relative;
  outline: none;
  border: none;
  font-size: var(--category-filter-select-text-size);
}

.category-filter .multiselect__input:focus::-webkit-input-placeholder {
  transition: text-indent 0.5s 0.5s ease;
  text-indent: 0%;
  opacity: 1;
}

.category-filter .multiselect__tag {
  position: relative;
  display: inline-block;

  padding: 5px;
  padding-right: 20px;
  border-radius: 5px;
  margin-left: 5px;
  margin-bottom: 5px;
  max-width: 100%;

  color: #fff;
  background: #777;
  line-height: 1;
  text-overflow: ellipsis;
  font-size: var(--category-pill-text-size);
}

.category-filter .multiselect__tag-icon {
  cursor: pointer;
  margin-left: 4px;
  position: absolute;
  right: 4px;
  top: 50%;
  transform: translateY(-50%);
  line-height: 1;
  font-weight: 700;
}

.category-filter .multiselect__tag-icon::after {
  content: "\00d7";
  color: #fff;
}

.category-filter .multiselect__tag-icon:hover::after {
  color: #ddd;
}

.category-filter .multiselect--active .multiselect__tags-wrap {
  display: none;
}

.category-filter .multiselect__content-wrapper {
  position: absolute;
  z-index: 300;
  max-height: 60vh;
  overflow-y: auto;
  overflow-x: hidden;
  margin-top: 15px;
  background: transparent;
}

.category-filter .multiselect__content {
  list-style: none;
  padding-inline-start: 0px;
  margin: 0px;
  padding: 6px 10px 6px 10px;
}

.category-filter .multiselect__element {
  display: flex;
}

.category-filter .multiselect__option {
  position: relative;

  color: #555;
  cursor: pointer;
  background: #fff;

  box-shadow: 0px 0px 8px rgba(0, 0, 0, 0.75);
  border-radius: 4px;
  transition: 0.4s;

  width: calc(var(--category-filter-width) - 25px);
  margin-left: -10px;
  margin-bottom: 5px;
  padding: 4px 26px 4px 10px;
}

.category-filter .multiselect__option:hover {
  background: rgba(170, 170, 170, 0.9);

  border-radius: 4px;
  box-shadow: 0px 0px 8px rgba(0, 0, 0, 1);
  transition: 0.4s;
}

.category-filter .multiselect__option--selected {
  box-shadow: 0px 0px 8px rgba(0, 0, 0, 1);
  border-radius: 8px;

  background: #777;
  color: #fff;
}
</style>
