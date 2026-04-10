<script setup>
    import { ref } from 'vue';
</script>

<template>
    <div class="layerItem">
        <div class="layerItem__top">
            <div class="layerItem__top__selectAll">
                <label for="selectAll">全選</label>
                <input type="checkbox" id="selectAll">
            </div>
            <div class="layerItem__top__buttons">
                <button>刪除圖層</button>
                <button>新增圖層</button>
            </div>
        </div>

        <table>
            <thead>
                <tr>
                    <th>名稱</th>
                    <th>類別</th>
                    <th>建立時間</th>
                    <th>編輯</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td></td>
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
            border-bottom: 3px solid #F2F2F2;

            &__selectAll {
                display: flex;
            }

            &__buttons {
                display: flex;
                gap: 4px;
            }
        }
    }
</style>