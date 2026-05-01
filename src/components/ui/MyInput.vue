<template>
    <input
    class="input"
    :placeholder="placeholder"
    >
  
</template>

<script setup>
const props = defineProps({
    placeholder: {
        type: String,
        default: "Введите текст"
    }
})

</script>

<style scoped lang="less">
.input {
    height: 50px;
    background: none;
    font-family: @font-main;
    width: 280px;
    font-weight: 400;
    font-size: 16px;
    line-height: 150%;
    letter-spacing: 0px;
    border: none;
    border-bottom: 1px solid grey;
}
</style>