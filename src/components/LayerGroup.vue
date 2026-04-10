<script setup>
    import { ref } from 'vue';

    const props = defineProps({
        layers: {
            type: Array,
            default: () => []
        }
    })

    const selectedItem = ref('');

    const expandAuthority = (id) => {
        const target = props.layers.find(item => item.id === id);
        target.isExpanded = !target.isExpanded;
    }

    const selectSubItem = (parentId, subId) => {
        selectedItem.value = `${parentId}-${subId}`;
    }

</script>

<template>
    <div class="accordion" v-if="layers && layers.length > 0">
        <div v-for="item in layers" :key="item.id">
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
                    @click="selectSubItem(item.id, subLayer.id)"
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
    padding: 4px;
    background: none;

    &__header {
        position: relative;
        padding-left: 30px;
        cursor: pointer;
        width: 100%;
        padding-top: 10px;
        padding-bottom: 10px;
        background: none;
        text-align: left;
        border: none;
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
        padding: 0 18px;
        background-color: white;
        display: none;
        overflow: hidden;
        cursor: pointer;

        &__item {
            padding: 5px 0px;
            &:hover {
                background-color: #a6ccfb;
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