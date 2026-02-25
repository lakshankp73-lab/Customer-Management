<template>
  <q-page class="home-page">
    <!-- Hero Section -->
    <section
      class="hero-section text-white bg-primary q-px-md q-py-xl row items-center justify-center relative-position"
      style="
        background-image: url('/images/abstract_dark_red_bg.png');
        background-size: cover;
        background-position: center;
        min-height: 90vh;
      "
    >
      <div
        class="hero-overlay absolute-full"
        style="background: rgba(0, 0, 0, 0.7); z-index: 1"
      ></div>

      <div
        class="row q-col-gutter-xl items-center relative-position"
        style="max-width: 1400px; z-index: 2; width: 100%"
      >
        <!-- Left Side: Text Content -->
        <div class="col-12 col-md-6 text-left q-py-xl">
          <div class="hero-content q-gutter-y-md">
            <h1
              class="text-weight-bolder q-ma-none lh-tight"
              style="font-size: 5.5rem; line-height: 1"
            >
              <span class="text-white">CM System</span> <span class="text-secondary">Pro</span>
              <div
                class="text-caption text-grey-5 q-mt-lg text-uppercase"
                style="font-size: 0.25em; letter-spacing: 6px; font-weight: 500"
              >
                By LAKSHAN
              </div>
            </h1>
            <p
              class="text-grey-4 q-py-lg text-weight-regular"
              style="font-size: 1.5rem; line-height: 1.6; max-width: 650px"
            >
              Our all-in-one Customer Management System provides everything you need to track leads,
              schedule appointments, analyze data, and grow your business seamlessly.
            </p>
            <div class="row q-gutter-sm q-mt-md">
              <q-btn
                size="lg"
                color="secondary"
                label="Start Free Trial"
                no-caps
                class="text-weight-bold button-glow"
              />
              <q-btn
                size="lg"
                outline
                color="white"
                label="Watch Demo"
                icon="play_circle_outline"
                no-caps
                class="text-weight-bold"
              />
            </div>
          </div>
        </div>

        <!-- Right Side: Dashboard Mockup -->
        <div class="col-12 col-md-6 flex justify-center">
          <div class="hero-mockup-side shadow-24 bg-dark relative-position">
            <div class="mockup-header row align-center q-px-md q-py-sm border-bottom">
              <div class="circles row q-gutter-xs">
                <span class="circle bg-negative"></span>
                <span class="circle bg-warning"></span>
                <span class="circle bg-positive"></span>
              </div>
            </div>
            <img
              src="/images/cms_dashboard_hq.png"
              alt="CMS Dashboard Showcase"
              style="width: 100%; height: auto; display: block"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="features-section bg-white q-py-xl q-px-md text-center">
      <div style="max-width: 1200px; margin: 0 auto; padding: 60px 0">
        <h6 class="text-secondary text-weight-bold text-uppercase q-mb-sm letter-spacing-1">
          Why Choose Us
        </h6>
        <h2 class="text-h3 text-weight-bold text-primary q-mt-none q-mb-xl">
          Everything You Need to Succeed
        </h2>

        <div class="row q-col-gutter-xl">
          <div class="col-12 col-md-3" v-for="(feature, index) in features" :key="index">
            <q-card
              flat
              class="feature-card bg-grey-1 column flex-center q-pa-lg full-height transition-card"
            >
              <q-btn
                round
                color="secondary"
                :icon="feature.icon"
                size="xl"
                class="q-mb-md icon-btn-glow"
                disable
              />
              <div class="text-h6 text-primary text-weight-bold q-mb-sm">{{ feature.title }}</div>
              <p class="text-body1 text-grey-7 custom-line-height">{{ feature.desc }}</p>
            </q-card>
          </div>
        </div>
      </div>
    </section>

    <!-- Info / Stats Section -->
    <section class="stats-section bg-primary text-white q-py-xl q-px-md">
      <div
        class="row items-center q-col-gutter-xl"
        style="max-width: 1200px; margin: 0 auto; padding: 40px 0"
      >
        <div class="col-12 col-md-6 column justify-center">
          <h2 class="text-h3 text-weight-bold q-mb-md">Built for Modern Businesses</h2>
          <p class="text-h6 text-grey-5 q-mb-lg text-weight-regular custom-line-height">
            Focus on what truly matters—building strong relationships with your customers. Our
            powerful CMS automates the repetitive tasks and provides actionable insights.
          </p>
          <q-list class="text-body1 text-grey-3 q-gutter-y-md">
            <q-item v-for="(point, i) in bulletPoints" :key="i" class="q-pa-none">
              <q-item-section avatar min-width="40px">
                <q-icon name="check_circle" color="secondary" size="md" />
              </q-item-section>
              <q-item-section>
                {{ point }}
              </q-item-section>
            </q-item>
          </q-list>
          <div class="q-mt-xl">
            <q-btn outline color="white" label="Discover More" no-caps size="lg" />
          </div>
        </div>

        <div class="col-12 col-md-6">
          <div class="stats-grid row q-col-gutter-md">
            <div class="col-6">
              <div
                class="bg-dark q-pa-xl rounded-borders text-center stat-card shadow-5 hover-lift"
              >
                <div class="text-h3 text-secondary text-weight-bolder">99%</div>
                <div class="text-subtitle1 text-grey-5 q-mt-sm">Uptime Guarantee</div>
              </div>
            </div>
            <div class="col-6">
              <div
                class="bg-dark q-pa-xl rounded-borders text-center stat-card shadow-5 hover-lift q-mt-xl"
              >
                <div class="text-h3 text-white text-weight-bolder">24/7</div>
                <div class="text-subtitle1 text-grey-5 q-mt-sm">Premium Support</div>
              </div>
            </div>
            <div class="col-6">
              <div
                class="bg-dark q-pa-xl rounded-borders text-center stat-card shadow-5 hover-lift"
                style="margin-top: -20px"
              >
                <div class="text-h3 text-white text-weight-bolder">10k+</div>
                <div class="text-subtitle1 text-grey-5 q-mt-sm">Active Users</div>
              </div>
            </div>
            <div class="col-6">
              <div
                class="bg-dark q-pa-xl rounded-borders text-center stat-card shadow-5 hover-lift q-mt-xl"
              >
                <div class="text-h3 text-secondary text-weight-bolder">50+</div>
                <div class="text-subtitle1 text-grey-5 q-mt-sm">Integrations</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Call to Action Section -->
    <section class="cta-section bg-secondary text-white text-center q-py-xl q-px-md">
      <div style="max-width: 800px; margin: 0 auto; padding: 60px 0">
        <h2 class="text-h3 text-weight-bold q-mb-md">Ready to Transform Your Business?</h2>
        <p class="text-h6 q-mb-xl text-weight-regular text-white" style="opacity: 0.9">
          Join thousands of businesses prioritizing their customer relationships today. No credit
          card required.
        </p>
        <div class="row justify-center q-gutter-md">
          <q-btn
            size="xl"
            color="primary"
            label="Create Free Account"
            no-caps
            class="text-weight-bold px-xl button-glow-dark"
          />
        </div>
      </div>
    </section>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const features = ref([
  {
    title: 'Lead Management',
    desc: 'Capture, track, and manage all your leads from a single dashboard beautifully.',
    icon: 'group_add',
  },
  {
    title: 'Smart Analytics',
    desc: 'Gain instant insights into sales performance and customer behaviors with charts.',
    icon: 'analytics',
  },
  {
    title: 'Automated Invoicing',
    desc: 'Generate elegant invoices quickly and receive payments effortlessly online.',
    icon: 'receipt_long',
  },
  {
    title: 'Task Scheduling',
    desc: 'Never miss an appointment or follow-up with our integrated smart calendar.',
    icon: 'event_available',
  },
])

const bulletPoints = ref([
  'Seamless synchronization across all your mobile devices and desktop',
  'Advanced role-based access control for your team completely secured',
  'Easy integration with popular email platforms and communication tools',
  'Real-time notifications so you are always connected',
])
</script>

<style lang="scss" scoped>
/* Typography & Utilities */
.lh-tight {
  line-height: 1.1;
}

.custom-line-height {
  line-height: 1.7;
}

.letter-spacing-1 {
  letter-spacing: 2px;
}

.text-underline-highlight {
  position: relative;
  display: inline-block;
  &::after {
    content: '';
    position: absolute;
    width: 100%;
    height: 8px;
    bottom: 5px;
    left: 0;
    background-color: rgba($secondary, 0.4);
    z-index: -1;
  }
}

/* Enhancements */
.button-glow {
  box-shadow: 0 4px 15px rgba($secondary, 0.4);
  transition:
    transform 0.3s,
    box-shadow 0.3s;
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba($secondary, 0.6);
  }
}

.button-glow-dark {
  box-shadow: 0 4px 15px rgba($primary, 0.4);
  transition:
    transform 0.3s,
    box-shadow 0.3s;
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba($primary, 0.8);
  }
}

.icon-btn-glow {
  box-shadow: 0 0 15px rgba($secondary, 0.3);
}

/* Layouts & Sections */
.hero-section {
  position: relative;
  overflow: hidden;
  min-height: 90vh;
}

.hero-mockup-side {
  width: 100%;
  max-width: 700px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  overflow: hidden;
  box-shadow:
    0 25px 50px -12px rgba(0, 0, 0, 0.8),
    0 0 30px rgba(211, 47, 47, 0.2);
  transform: perspective(1000px) rotateY(-5deg) rotateX(2deg);
  transition: transform 0.5s ease;
  &:hover {
    transform: perspective(1000px) rotateY(0deg) rotateX(0deg);
  }
}

.mockup-header {
  background-color: #1a1a1a;
  border-bottom: 1px solid #333;
}

.circle {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  display: inline-block;
}

/* Animations & Transitions */
.transition-card {
  transition: all 0.3s ease;
  border-radius: 12px;
  border: 1px solid transparent;
  &:hover {
    transform: translateY(-10px);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
    border-color: rgba($secondary, 0.2);
  }
}

.hover-lift {
  transition: transform 0.3s ease;
  &:hover {
    transform: translateY(-5px);
  }
}

.stat-card {
  border: 1px solid rgba(255, 255, 255, 0.05);
}
</style>
