<script setup>
import { ref } from 'vue';

const props = defineProps({
  layerGroups: {
    type: Array,
    default: () => [],
  },
});

const emit = defineEmits(['selectLayerGroup']);

const selectedItem = ref('');

const expandAuthority = (id) => {
  const target = props.layerGroups.find((item) => item.id === id);
  target.isExpanded = !target.isExpanded;
};

const handleLayerGroupClick = (parentId, groupId) => {
  selectedItem.value = `${parentId}-${groupId}`;
  emit('selectLayerGroup', groupId);
};
</script>

<template>
  <div class="accordion" v-if="layerGroups && layerGroups.length > 0">
    <div v-for="item in layerGroups" :key="item.id">
      <button
        class="accordion__header"
        :class="{ 'accordion__header--active': item.isExpanded }"
        @click="expandAuthority(item.id)"
      >
        {{ item.name }}
      </button>
      <div class="accordion__panel">
        <div
          v-for="subLayer in item.subLayers"
          :key="subLayer.id"
          @click="handleLayerGroupClick(item.id, subLayer.id)"
          class="accordion__panel__item"
          :class="{ 'accordion__panel--active': selectedItem === `${item.id}-${subLayer.id}` }"
        >
          <p>{{ subLayer.name }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.accordion {
  padding: 10px 4px;
  background: none;

  &__header {
    position: relative;
    width: 100%;
    padding-top: 10px;
    padding-bottom: 10px;
    padding-left: 25px;
    background: none;
    border: none;
    text-align: left;
    outline: none;
    transition: 0.4s;

    &::before {
      content: '+';
      position: absolute;
      left: 5px;
      font-size: 15px;
    }

    &:hover {
      background-color: #a6ccfb;
      cursor: pointer;
    }

    &--active {
      &::before {
        content: '-';
      }

      & + .accordion__panel {
        display: block;
      }
    }
  }

  &__panel {
    background-color: white;
    display: none;
    overflow: hidden;

    &__item {
      padding-top: 5px;
      padding-bottom: 5px;
      padding-left: 25px;

      &:hover {
        background-color: #a6ccfb;
        cursor: pointer;
      }

      p {
        margin: 0px;
      }
    }

    &--active {
      background-color: #a6ccfb;
    }
  }
}
</style>
