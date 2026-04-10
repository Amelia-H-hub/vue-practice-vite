<script setup>
    import { ref, onMounted } from 'vue';
    import axios from 'axios';
    import LayerGroup from '@/components/LayerGroup.vue';
    import LayerItem from '@/components/LayerItem.vue'

    const parentLayerGroups = ref([]);
    const layerGroups = ref([]);
    const joinedLayers = ref([]);

    const getParentLayerGroups = async () => {
        try {
            const response = await axios.get('../public/data/ParentLayerGroups.json');
            parentLayerGroups.value = response.data;
            console.log('Parent Layer Groups: ', parentLayerGroups.value);
        } catch (error) {
            console.error('Failed getting parent layer group data: ', error);
        }
    };

    const getLayerGroups = async () => {
        try {
            const response = await axios.get('../public/data/LayerGroups.json');
            layerGroups.value = response.data;
            console.log('Layer Groups: ', layerGroups.value)
        } catch (error) {
            console.error('Failed getting layer groups: ', error);
        }
    };

    const joinLayerGroups = () => {
        const joinedData = parentLayerGroups.value.map(item => {
            const subLayers = layerGroups.value.filter(subItem => {
                return subItem.parentId === item.id;
            });

            return {
                ...item,
                subLayers: subLayers,
                isExpanded: false
            };
        });

        joinedLayers.value = joinedData;
        console.log('Joined Data: ', joinedLayers);
    };

    onMounted(async () => {
        await getParentLayerGroups();
        await getLayerGroups();
        joinLayerGroups();
    });
</script>

<template>
    <div class="layout">
        <LayerGroup :layers="joinedLayers" class="layout__layerGroup"/>
        <LayerItem class="layout__layerItem" />
    </div>
</template>

<style lang="scss" scoped>
    body {
        width: 100%;
        height: 100%;
        padding: 0px;
        margin: 0px;
        font-family: Noto Sans TC;
        font-size: 14px;
    }

    button,
    input[type="checkbox"],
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
            border-right: 1px solid #F2F2F2;
            overflow-y: auto;
        }

        &__layerItem {
            flex: 1;
        }
    }
</style>
