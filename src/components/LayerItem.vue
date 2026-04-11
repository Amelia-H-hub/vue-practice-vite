<script setup>
import { computed, onMounted } from 'vue'

const props = defineProps({
  layerItems: {
    type: Array,
    default: () => []
  }
});

const emit = defineEmits(['update:allSelected']);

const isAllSelected = computed({
  get() {
    return props.layerItems.length > 0 && props.layerItems.every(item => item.isSelected);
  },

  set(value) {
    emit('update:allSelected', value)
  }
});

onMounted(() => {
  console.log('Layer Items: ', props.layerItems);
});
</script>

<template>
  <div class="layerItem">
    <div class="layerItem__top">
      <div class="layerItem__top__selectAll">
        <label for="selectAll">全選</label>
        <input type="checkbox" v-model="isAllSelected" id="selectAll" />
      </div>
      <div class="layerItem__top__buttons">
        <button>刪除圖層</button>
        <button>新增圖層</button>
      </div>
    </div>

    <table>
      <thead>
        <tr>
          <th style="width: 20px"></th>
          <th style="width: 250px">名稱</th>
          <th style="width: 50px">類別</th>
          <th style="width: 150px">建立時間</th>
          <th style="width: 50px">編輯</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in layerItems" :key="item.id">
          <td>
            <input type="checkbox" v-model="item.isSelected" id="selectLayer" />
          </td>
          <td>{{ item.name }}</td>
          <td class="text-center">{{ item.category }}</td>
          <td class="text-center">{{ item.createTime }}</td>
          <td class="text-center">
            <button>編輯</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style lang="scss" scoped>
.layerItem {
  padding: 10px;
  width: 100%;

  &__top {
    display: flex;
    gap: 4px;
    padding-bottom: 8px;
    border-bottom: 3px solid #f2f2f2;

    &__selectAll {
      display: flex;
    }

    &__buttons {
      display: flex;
      gap: 4px;
    }
  }

  table {
    width: 100%;

    th {
      text-align: center;
    }
  }
}

.text-center {
  text-align: center;
}
</style>
