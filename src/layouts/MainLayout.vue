<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar class="q-py-md q-px-xl">
        <!-- Logo Area -->
        <q-btn flat no-caps no-wrap to="/" class="q-pa-xs">
          <div class="column items-start" style="line-height: normal">
            <div class="text-h5 text-weight-bold">
              <span class="text-secondary">CM System</span> Pro
            </div>
            <div
              class="text-caption text-grey-5 text-uppercase"
              style="font-size: 0.6em; letter-spacing: 1px; margin-top: -2px"
            >
              By LAKSHAN
            </div>
          </div>
        </q-btn>

        <q-space />

        <!-- Desktop Navigation -->
        <div class="gt-sm desktop-nav">
          <q-btn flat label="Home" to="/" class="nav-btn" />
          <q-btn flat label="Features" to="#features" class="nav-btn" />
          <q-btn flat label="Pricing" to="#pricing" class="nav-btn" />
          <q-btn flat label="Contact" to="#contact" class="nav-btn" />
          <q-btn outline color="secondary" label="Login" class="q-ml-md" />
          <q-btn color="secondary" label="Get Started" class="q-ml-sm" />
        </div>

        <!-- Mobile Menu Toggle -->
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          @click="toggleRightDrawer"
          class="lt-md"
        />
      </q-toolbar>
    </q-header>

    <!-- Mobile Navigation Drawer -->
    <q-drawer v-model="rightDrawerOpen" side="right" bordered class="bg-dark text-white">
      <q-list class="q-pa-md">
        <q-item-label header class="text-weight-bold text-h6 text-white q-mb-md">
          <div style="line-height: 1.2"><span class="text-secondary">CM System</span> Pro</div>
          <div
            class="text-caption text-grey-5 text-uppercase"
            style="font-size: 0.6em; letter-spacing: 1px"
          >
            By LAKSHAN
          </div>
        </q-item-label>

        <q-item clickable v-ripple to="/" exact>
          <q-item-section>
            <q-item-label>Home</q-item-label>
          </q-item-section>
        </q-item>

        <q-item clickable v-ripple>
          <q-item-section>
            <q-item-label>Features</q-item-label>
          </q-item-section>
        </q-item>

        <q-item clickable v-ripple>
          <q-item-section>
            <q-item-label>Pricing</q-item-label>
          </q-item-section>
        </q-item>

        <q-item clickable v-ripple>
          <q-item-section>
            <q-item-label>Contact</q-item-label>
          </q-item-section>
        </q-item>

        <q-separator color="grey-8" class="q-my-md" />

        <div class="q-px-sm column q-gutter-y-sm">
          <q-btn outline color="secondary" label="Login" class="full-width" />
          <q-btn color="secondary" label="Get Started" class="full-width" />
        </div>
      </q-list>
    </q-drawer>

    <q-page-container class="bg-grey-1">
      <router-view />

      <!-- Global Footer -->
      <footer class="bg-primary text-grey-5 q-py-xl">
        <div class="row justify-center q-px-xl q-col-gutter-lg">
          <div class="col-12 col-md-4">
            <div class="text-h6 text-white text-weight-bold q-mb-md">
              <div style="line-height: 1.2"><span class="text-secondary">CM System</span> Pro</div>
              <div
                class="text-caption text-grey-5 text-uppercase q-mt-xs"
                style="font-size: 0.6em; letter-spacing: 1px"
              >
                By LAKSHAN
              </div>
            </div>
            <p>
              We provide the best Customer Management tools to help your business grow smoothly and
              efficiently.
            </p>
          </div>
          <div class="col-12 col-md-2">
            <div class="text-subtitle1 text-white text-weight-bold q-mb-md">Product</div>
            <div class="q-gutter-y-xs column text-body2">
              <a href="#" class="footer-link">Features</a>
              <a href="#" class="footer-link">Pricing</a>
              <a href="#" class="footer-link">Integrations</a>
            </div>
          </div>
          <div class="col-12 col-md-2">
            <div class="text-subtitle1 text-white text-weight-bold q-mb-md">Company</div>
            <div class="q-gutter-y-xs column text-body2">
              <a href="#" class="footer-link">About Us</a>
              <a href="#" class="footer-link">Careers</a>
              <a href="#" class="footer-link">Contact</a>
            </div>
          </div>
          <div class="col-12 col-md-4">
            <div class="text-subtitle1 text-white text-weight-bold q-mb-md">
              Subscribe to Newsletter
            </div>
            <p class="text-body2">Get the latest news and updates directly in your inbox.</p>
            <q-input
              dark
              outlined
              dense
              v-model="email"
              placeholder="Your email address"
              color="secondary"
              bg-color="dark"
            >
              <template v-slot:append>
                <q-btn round dense flat icon="send" color="secondary" />
              </template>
            </q-input>
          </div>
        </div>
        <q-separator dark class="q-my-xl" style="opacity: 0.2" />
        <div class="text-center text-body2">
          &copy; {{ new Date().getFullYear() }} CM System Pro By LAKSHAN. All rights reserved.
        </div>
      </footer>
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'

const rightDrawerOpen = ref(false)
const email = ref('')

function toggleRightDrawer() {
  rightDrawerOpen.value = !rightDrawerOpen.value
}
</script>

<style lang="scss" scoped>
.desktop-nav .nav-btn {
  font-weight: 500;
  text-transform: none;
  font-size: 16px;
  margin: 0 4px;
}

.desktop-nav .nav-btn:hover {
  color: $secondary;
}

.footer-link {
  color: #9e9e9e;
  text-decoration: none;
  transition: color 0.3s;
}

.footer-link:hover {
  color: $secondary;
}
</style>
