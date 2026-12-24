<script setup> 
import { RouterLink, RouterView } from 'vue-router' 
</script> 

<template>
  <v-app>
    <v-app-bar elevation="2" class="app-bar">
      <v-container fluid class="d-flex align-center">
          <v-app-bar-title class="flex-0-0 mr-8 app-bar-title">
            My Application
          </v-app-bar-title>
          <div class="d-flex align-center ga-5">
            <RouterLink to="/">หน้าแรก</RouterLink>
            <RouterLink to="/about">เกี่ยวกับ</RouterLink>
            <RouterLink to="/contact">ติดต่อเรา</RouterLink>
          </div>
          <div class="d-flex align-center ga-2 ml-auto">
            <v-btn to="/login" variant="text">
              เข้าสู่ระบบ
            </v-btn>
            <v-btn to="/register" variant="text">
              ลงทะเบียน
            </v-btn>
          </div>
      </v-container>
    </v-app-bar>
    <v-main>
      <RouterView/>
    </v-main>
  </v-app>
</template>

<style scoped> 
  a{
    text-decoration: none;
    color:#ffffff;
  }
  a:hover{
    color:#ffffff;
  }
  .router-link-active{
    /* color: rgb(204, 61, 85); */
    font-weight: bold;
    background-color: rgb(255, 255, 255, 0.2);
    border-radius: 5px;
    padding: 2px;
  }
  .app-bar{
    background: #b50b0b;
    background: linear-gradient(90deg, rgba(181, 11, 11, 1) 0%, rgba(255, 105, 105, 1) 50%, rgba(145, 7, 28, 1) 100%);
    height: 60px;
  }
  .app-bar-title{
    color: white;
  }
</style>