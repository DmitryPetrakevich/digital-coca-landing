<template>
    <div class="page-header">
        <div class="container">
            <div class="logo">
                <img class="logo-img" :src="logoIocn">
                <p class="logo-title">coca</p>
            </div>

            <div class="right-block">
                <div class="nav">
                    <a href="#" class="nav-link">Home</a>
                    <a href="#" class="nav-link">About</a>
                    <a href="#" class="nav-link">Blog</a>
                    <a href="#" class="nav-link">Pricing</a>
                </div>

                <a href="#" class="contact-us">Contact Us -></a>

            </div>

        </div>
    </div>
  
</template>

<script setup>
import logoIocn from "@/assets/logo.svg"

</script>

<style scoped lang="less">
.page-header {
    display: flex;
    justify-content: center;
    height: 100px;
    width: 100%;
    padding: 0 40px;
    background-color: rgb(237, 237, 237);
}

.container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    font-family: @font-main;
    align-items: center;
    width: 100%;
    height: 100%;
    max-width: 1200px;
    // background-color: red; 
}

.logo {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 12px;
}

.logo-img {
    width: 42px;
    height: 42px;
}

.logo-title {
    color: #101010;
    font-size: 40px;
    font-weight: 700;
}

.right-block {
    display: flex;
    flex-direction: row;
    gap: 70px;
}

.nav {
    display: flex;
    flex-direction: row;
    gap: 30px;

    &-link {
        font-weight: 500;
        font-size: 16px;
        line-height: 26px;
        letter-spacing: 0px;
        color: #1D1E25;
        text-decoration: none;

        &:hover {
            text-decoration: underline;
            text-underline-offset: 6px;
            font-weight: 600;
        }
    }
}

.contact-us {
    font-weight: 500;
    font-size: 16px;
    line-height: 24px;
    letter-spacing: 0px;
    color: #000000;
    text-decoration: underline;
    text-underline-offset: 6px;
    text-decoration-thickness: 1px;
}
</style>