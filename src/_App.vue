
<template>
  <v-app>
    <v-app-bar elevation="2">
      <v-container fluid class="d-flex align-center">

        <!-- App Bar Title -->
        <v-app-bar-title class="flex-0-0 mr-8">
          My Application
        </v-app-bar-title>

        <!-- เมนูด้านซ้าย -->
        <div class="d-flex align-center ga-5">
          <RouterLink to="/">หน้าแรก</RouterLink>
          <RouterLink to="/about">เกี่ยวกับ</RouterLink>
          <RouterLink to="/contact">ติดต่อเรา</RouterLink>
        </div>

        <!-- เมนูด้านขวา -->
        <div class="d-flex align-center ga-3 ml-auto">
          <v-btn to="/login" variant="text">
            เข้าสู่ระบบ
          </v-btn>
          <v-btn to="/register" color="primary">
            ลงทะเบียน
          </v-btn>
        </div>

      </v-container>
    </v-app-bar>

    <v-main>
      <RouterView />
    </v-main>
  </v-app>
</template>

<style scoped>
a {
  text-decoration: none;
  color: #333;
}

a:hover {
  color: #1976D2;
}

.router-link-active {
  color: #1976D2;
  font-weight: bold;
}
</style>
