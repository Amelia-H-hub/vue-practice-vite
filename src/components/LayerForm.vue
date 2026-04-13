<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false,
  },
  method: {
    type: String,
    default: 'create',
  },
  layerData: {
    type: Object,
    default: null,
  },
});

const emit = defineEmits(['closeModal', 'submit']);

const localData = ref({
  name: '',
  category: '',
});

watch(
  () => props.layerData,
  (newData) => {
    if (newData) {
      localData.value = { ...newData };
    } else {
      localData.value = {
        name: '',
        category: '',
      };
    }
  },
  { immediate: true },
);

const categoryOptions = [
  { value: '0', label: '基礎' },
  { value: '1', label: '警戒' },
  { value: '2', label: '監測' },
];

const handleSubmit = () => {
  if (props.method === 'create') {
    localData.value = {
      ...localData.value,
      createTime: new Date().toISOString(),
    };
  }

  emit('submit', {
    method: props.method,
    data: localData.value,
  });
};

const handleCancel = () => {
  emit('closeModal');
};
</script>

<template>
  <div class="formMask" v-if="isOpen">
    <div class="formMask__modal">
      <h2>{{ method === 'create' ? '新增圖層' : '編輯圖層' }}</h2>
      <form @submit.prevent="handleSubmit">
        <div class="formMask__modal__body">
          <div class="formMask__modal__body__field">
            <label for="layerName">圖層名稱</label>
            <input v-model="localData.name" type="text" id="layerName" required />
          </div>
          <div class="formMask__modal__body__field">
            <label for="layerType">圖層類別</label>
            <select v-model="localData.category" id="layerType" required>
              <option
                v-for="category in categoryOptions"
                :key="category.value"
                :value="category.label"
              >
                {{ category.label }}
              </option>
            </select>
          </div>
        </div>
        <div class="formMask__modal__buttons">
          <button type="submit">{{ method === 'create' ? '新增' : '更新' }}</button>
          <button @click="handleCancel" type="button">取消</button>
        </div>
      </form>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.formMask {
  width: 100%;
  height: 100%;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 999;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;

  &__modal {
    background-color: white;
    border-radius: 10px;
    width: 500px;

    h2 {
      margin: 0px;
      padding: 15px 20px;
      border-radius: 10px 10px 0px 0px;
      background-color: #bbdefb;
    }

    form {
      padding: 30px 20px;
    }

    &__body {
      display: flex;
      flex-direction: column;
      gap: 8px;

      &__field {
        display: flex;
        gap: 4px;
      }
    }

    &__buttons {
      display: flex;
      gap: 8px;
      margin-top: 20px;
    }
  }
}
</style>
