<template>
    <button
    class="btn"
    >
        <slot></slot>
    </button>
  
</template>

<script setup>

</script>

<style scoped lang="less">
.btn {
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 100px;
    padding: 16px 32px;
    background-color: #1D1E25;
    font-family: @font-main;
    font-weight: 700;
    font-size: 16px;
    line-height: 24px;
    letter-spacing: 0px;
    cursor: pointer;
    color: #FFFFFF;
}
</style>