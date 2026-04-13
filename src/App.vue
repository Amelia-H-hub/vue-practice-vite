<script setup>
import { ref, onMounted, computed } from 'vue';
import axios from 'axios';
import dayjs from 'dayjs';
import LayerGroup from '@/components/LayerGroup.vue';
import LayerItem from '@/components/LayerItem.vue';
import LayerForm from './components/LayerForm.vue';

const parentLayerGroups = ref([]);
const layerGroups = ref([]);
const joinedLayers = ref([]);
const layers = ref([]);
const selectedLayerGroupId = ref(null);
const isOpenModal = ref(false);
const modalMethod = ref('');
const selectedLayerData = ref(null);

const getParentLayerGroups = async () => {
  try {
    const response = await axios.get('../public/data/ParentLayerGroups.json');
    parentLayerGroups.value = response.data;
  } catch (error) {
    console.error('Failed getting parent layer group data: ', error);
  }
};

const getLayerGroups = async () => {
  try {
    const response = await axios.get('../public/data/LayerGroups.json');
    layerGroups.value = response.data;
  } catch (error) {
    console.error('Failed getting layer groups: ', error);
  }
};

const getLayers = async () => {
  try {
    const response = await axios.get('../public/data/Layers.json');
    layers.value = response.data.map((item) => {
      const formattedTime = dayjs(item.createTime).format('YYYY/MM/DD HH:mm');
      return {
        ...item,
        createTime: formattedTime,
        isSelected: false,
      };
    });
  } catch (error) {
    console.error('Failed getting layers data: ', error);
  }
};

const joinLayerGroups = () => {
  const joinedData = parentLayerGroups.value.map((item) => {
    const subLayers = layerGroups.value.filter((subItem) => {
      return subItem.parentId === item.id;
    });

    return {
      ...item,
      subLayers: subLayers,
      isExpanded: false,
    };
  });

  joinedLayers.value = joinedData;
};

const handleLayerGroupSelect = (groupId) => {
  selectedLayerGroupId.value = groupId;
};

const filteredLayerItems = computed(() => {
  if (!selectedLayerGroupId.value) [];

  return layers.value.filter((layerItem) => layerItem.groupId === selectedLayerGroupId.value);
});

const handleAllSelected = (value) => {
  filteredLayerItems.value.forEach((item) => {
    item.isSelected = value;
  });
};

const handleOpenModal = (method, data = null) => {
  modalMethod.value = method;

  if (method === 'edit' && data) {
    selectedLayerData.value = { ...data };
  } else {
    selectedLayerData.value = {
      id: layers.value.length + 1,
      name: '',
      groupId: selectedLayerGroupId.value,
      category: '',
    };
  }

  isOpenModal.value = true;
};

const handleLayerFormSubmit = (payload) => {
  if (payload.method === 'create') {
    const newLayer = {
      ...payload.data,
      createTime: dayjs().format('YYYY/MM/DD HH:mm'),
      isSelected: false,
    };
    layers.value.push(newLayer);
  } else {
    const index = layers.value.findIndex((item) => item.id === payload.data.id);
    if (index !== -1) {
      layers.value.splice(index, 1, { ...payload.data });
    }
  }

  isOpenModal.value = false;
};

const handleDelete = (deleteIds) => {
  if (deleteIds && deleteIds.length > 0) {
    layers.value = layers.value.filter((item) => !deleteIds.includes(item.id));
  }
};

onMounted(async () => {
  await getParentLayerGroups();
  await getLayerGroups();
  await getLayers();
  joinLayerGroups();
});
</script>

<template>
  <div class="layout">
    <LayerGroup
      :layerGroups="joinedLayers"
      @selectLayerGroup="handleLayerGroupSelect"
      class="layout__layerGroup"
    />
    <LayerItem
      :layerItems="filteredLayerItems"
      :selectedLayerGroupId="selectedLayerGroupId"
      @update:allSelected="handleAllSelected"
      @createLayer="handleOpenModal"
      @editLayer="handleOpenModal"
      @deleteLayer="handleDelete"
      class="layout__layerItem"
    />
    <LayerForm
      :isOpen="isOpenModal"
      :method="modalMethod"
      :layerData="selectedLayerData"
      @submit="handleLayerFormSubmit"
      @closeModal="isOpenModal = false"
    />
  </div>
</template>

<style lang="scss">
body {
  width: 100%;
  height: 100%;
  padding: 0px;
  margin: 0px;
  font-family: Noto Sans TC;
  font-size: 14px;
}

button,
input[type='checkbox'],
select {
  cursor: pointer;
}

.layout {
  display: flex;
  width: 100%;
  height: 100%;
  overflow: hidden;

  &__layerGroup {
    flex: 0 0 200px;
    border-right: 1px solid #f2f2f2;
    overflow-y: auto;
  }

  &__layerItem {
    flex: 1;
  }
}
</style>
