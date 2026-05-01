<template>
  <div class="hero">
    <div class="hero__container">
      <div class="hero__blob-pink">
        <img :src="pinkBlob" alt="" />
      </div>

      <div class="hero__content">
        <h1 class="title">
          Digitally forward <br />
          creative
        </h1>

        <div class="description">
          <hr class="description-divider" />
          <p class="description-text">
            When it comes to interactive <br />
            marketing, we've got you covered. <br />
            Be where the world is going <br />
          </p>
        </div>

        <div class="cta">
          <MyInput placeholder="Enter your email" />
          <MyButton>Try for free</MyButton>
        </div>
      </div>

      <div class="right__block">
        <div class="graphs">
          <div class="hero__blob-blue">
            <img :src="blueBlob" alt="" />
          </div>

          <div class="graph1__block">
            <div class="graph1">
              <h3 class="graph-title">Sales Report</h3>
              <img :src="graph1" />
            </div>

          <div class="statistics">
            <div class="statistics__column">
              <h4 class="statistics-title">Sales</h4>
              <p class="statistics-sum">$31,092</p>
              <p  class="statistics-profit"> 
                <span style="color: #60D39C; margin-right: 6px">↑ 4.2%</span> from last year
              </p>
            </div>

            <div class="statistics__column">
              <h4 class="statistics-title">Marketing</h4>
              <p class="statistics-sum">$29,128</p>
              <p  class="statistics-profit"> 
                <span style="color: #E35454; margin-right: 6px">↓ 1.2%</span> from last year
              </p>
            </div>
          </div>
          </div>


          <div class="graph2">
            <h3 class="graph-title">Customer Growth</h3>
            <img :src="graph2" />
          </div>
        </div>


      </div>
    </div>
  </div>
</template>

<script setup>
import MyButton from "../ui/MyButton.vue";
import MyInput from "../ui/MyInput.vue";
import pinkBlob from "../../assets/background/pink-blob.svg";
import blueBlob from "../../assets/background/blue-blob.svg";

import graph1 from "../../assets/icons/hero/graph1.svg";
import graph2 from "../../assets/icons/hero/graph2.svg";
</script>

<style scoped lang="less">
.hero {
  display: flex;
  justify-content: center;
  position: relative;
  width: 100%;
  height: 800px;
  padding: 0 40px;
  background-color: rgb(245, 249, 249);

  &__container {
    display: flex;
    flex-direction: row;
    justify-content: flex-start;
    width: 100%;
    height: 100%;
    max-width: 1200px;
  }

  &__content {
    display: flex;
    flex-direction: column;
    margin-top: 85px;
  }

  &__blob-pink {
    position: absolute;
    top: 15px;
    left: 50px;
    width: 530px;
    height: 530px;
    z-index: 0;
    pointer-events: none;
  }

  &__blob-blue {
    position: absolute;
    top: 150px;
    left: auto;
    width: 530px;
    height: 530px;
    z-index: 0;
    pointer-events: none;
  }
}

.title {
  font-family: @font-main;
  font-weight: 700;
  font-size: 80px;
  line-height: 120%;
  letter-spacing: -3px;
  vertical-align: middle;
  margin-bottom: 115px;
}

.description {
  display: flex;
  flex-direction: row;
  margin-bottom: 70px;

  &-divider {
    width: 75px;
    border: none;
    border-top: 2px solid #000000;
    margin: 20px 25px 0 0;
  }

  &-text {
    font-family: @font-main;
    font-weight: 600;
    font-size: 32px;
    line-height: 42px;
    letter-spacing: -1px;
    vertical-align: middle;
  }
}

.cta {
  display: flex;
  flex-direction: row;
  gap: 15px;
}

.right__block {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.graphs {
  display: flex;
  flex-direction: row;
  width: 100px;
  height: 100%;
  margin-left: 30px;
}

.graph1__block {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.graph1 {
  max-width: 420px;
  max-height: 345px;
  background-color: #ffffff;
  border: 1px solid #f9f8f8;
  padding: 20px;
  margin-top: 155px;
  z-index: 10;
}

.graph2 {
  max-width: 210px;
  max-height: 220px;
  background-color: #ffffff;
  border: 1px solid #f9f8f8;
  padding: 20px;
  margin-top: 105px;
  margin-left: -80px;
  z-index: 11;
}

.graph-title {
  margin-bottom: 15px;
}

.statistics {
  display: flex;
  flex-direction: row;
  justify-content: space-between;

  width: 420px;
  height: 120px;
  border-radius: 8px;
  padding: 20px;
  gap: 24px;
  background-color: #000000;
  z-index: 10;

  &-title {
    font-family: Inter;
    font-weight: 600;
    font-size: 14px;
    line-height: 20px;
    margin-bottom: 4px;
    letter-spacing: 0px;
    color: #5C616F;
  }

  &-sum {
    font-family: Inter;
    font-weight: 700;
    font-style: Bold;
    font-size: 20px;
    line-height: 26px;
    letter-spacing: 0px;
    color: #FFFFFF;
    margin-bottom: 7px;
  }

  &-profit {
    font-family: Inter;
    font-weight: 400;
    font-size: 14px;
    line-height: 22px;
    letter-spacing: -0.5px;
    color: #5C616E
  }
}
</style>
