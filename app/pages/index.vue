<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Green and Yellow weddings",
  category: "Wedding planner",
  categories: ["Wedding planner", "Event planner"],
  complete_address: {
    street: "Office 316, Arcade Center, F-11 Markaz",
    borough: "F-11 Markaz",
    city: "Islamabad",
    postal_code: "46000",
    country: "PK"
  },
  phone: "+92 321 5045520",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 33.683089599999995,
  longitude: 72.9884507,
  timezone: "Asia/Karachi",
  place_id: "ChIJ8ebLduO93zgR5wYAm0ThtPo",
  link: "https://www.google.com/maps/place/Green+and+Yellow+weddings/data=!4m7!3m6!1s0x38dfbde376cbe6f1:0xfab4e1449b0006e7!8m2!3d33.6830896!4d72.9884507!16s%2Fg%2F12vr3nmxw!19sChIJ8ebLduO93zgR5wYAm0ThtPo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "Muhammad Sajjad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIg9PH7Ly9bdCNeB1Ni_a6-Cdn2XK-OnMyYLWmLmlYxdf8p1A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Ishaq best prsan",
      text_original: "Ishaq best prsan",
      published_at: "2025-11-28T16:02:50.594162Z",
      author_url: "https://www.google.com/maps/contrib/112734605547331780360/reviews?hl=en-US"
    }
  ]
}

const brand = {
  brand: '#10b981',
  brandDark: '#059669',
  brandSoft: '#ecfdf5',
  brandInk: '#065f46'
}

const mobileMenuOpen = ref(false)
const reviewExpanded = ref(false)

const cleanedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.join(', ')
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanedAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(cleanedAddress.value)}&output=embed`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `${business.title} is a professional wedding and event planner located in F-11 Markaz, Islamabad. Rated 5.0 out of 5 stars. Contact us for your next event.`,
  ogTitle: `${business.title} | Wedding & Event Planner in Islamabad`,
  ogDescription: `Professional wedding planning and event coordination services in Islamabad. Rated 5.0 stars.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Wedding & Event Planner`,
  twitterDescription: `Professional wedding planning and event coordination in Islamabad.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: '',
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': brand.brand,
      '--brand-dark': brand.brandDark,
      '--brand-soft': brand.brandSoft,
      '--brand-ink': brand.brandInk
    }"
  >
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-serif font-semibold tracking-tight text-stone-900 hover:text-(--brand-ink) transition-colors">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-all duration-200 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-stone-600 hover:text-stone-900 rounded-lg focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          Reviews
        </a>
        <a 
          href="#contact" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          Contact
        </a>
        <div class="pt-2">
          <a 
            :href="telLink"
            class="flex items-center justify-center w-full px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
              <span>{{ business.review_rating }}.0 Google Rating ({{ business.review_count }} review)</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-stone-900 tracking-tight text-balance">
              {{ business.title }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-600 font-normal leading-relaxed text-balance">
              Professional wedding planner and event coordination services based in F-11 Markaz, Islamabad. Crafting unforgettable celebrations tailored to your vision.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
              <a 
                :href="telLink"
                class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-all duration-200 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                Contact for Booking
              </a>
              <a 
                :href="directionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 text-base font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-xl transition-all duration-200 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-stone-500"
              >
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2" />
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-stone-200 bg-stone-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Location</p>
                <p class="text-sm font-medium text-stone-900">F-11 Markaz, Islamabad</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Client Rating</p>
                <p class="text-sm font-medium text-stone-900">5.0 / 5.0 (Verified Google Review)</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-globe" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Primary Service</p>
                <p class="text-sm font-medium text-stone-900">Wedding & Event Planning</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto space-y-8">
            <div class="space-y-4 text-center">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900">About Our Practice</h2>
              <div class="w-16 h-1 bg-(--brand) mx-auto rounded-full"></div>
            </div>
            
            <div class="prose prose-stone max-w-none text-stone-600 text-lg leading-relaxed space-y-6 text-center">
              <p>
                Green and Yellow weddings provides expert wedding planning and event coordination services located in the heart of Islamabad at F-11 Markaz. Dedicated to orchestrating memorable celebrations, we work closely with clients to bring their dream events to life with meticulous attention to detail and professional guidance.
              </p>
              <p>
                Whether you are planning an intimate gathering or a grand wedding ceremony, our experienced team ensures a seamless planning experience from concept to execution.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-32 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900">Our Offerings</h2>
            <p class="text-stone-600 text-base">Comprehensive event management and wedding planning services tailored to your exact needs.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="category in business.categories" :key="category" class="bg-white p-8 rounded-2xl border border-stone-200 shadow-2xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-stone-900">{{ category }}</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional coordination, meticulous vendor management, and bespoke event design to make your special day effortless and extraordinary.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900">Client Reviews</h2>
            <p class="text-stone-600 text-base">Read feedback from clients who have trusted us with their special occasions.</p>
          </div>

          <div class="max-w-3xl mx-auto">
            <div class="bg-stone-50 border border-stone-200 rounded-2xl p-8 sm:p-10 shadow-2xs space-y-6">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-stone-200">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                    MS
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900">Muhammad Sajjad</h4>
                    <p class="text-xs text-stone-500">Google Review · a year ago</p>
                  </div>
                </div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
              </div>

              <blockquote class="text-stone-700 italic text-lg leading-relaxed">
                "{{ business.user_reviews[0].Description }}"
              </blockquote>

              <div class="pt-4 flex items-center justify-between text-xs text-stone-500">
                <span>Verified review source: Google Maps</span>
                <a 
                  :href="business.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="text-(--brand-ink) hover:underline font-medium inline-flex items-center gap-1"
                >
                  View on Google Maps <UIcon name="i-lucide-globe" class="w-3.5 h-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="contact" class="py-20 lg:py-32 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900">Visit Our Office</h2>
            <p class="text-stone-600 text-base">Drop by our office or get in touch to schedule a consultation for your event.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center max-w-5xl mx-auto">
            <div class="space-y-6 bg-white p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-2xs">
              <h3 class="text-2xl font-serif font-bold text-stone-900">Contact Details</h3>

              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Address</p>
                    <p class="text-stone-900 font-medium mt-0.5">{{ cleanedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Phone</p>
                    <a :href="telLink" class="text-stone-900 font-medium hover:text-(--brand-ink) mt-0.5 block">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-stone-200 flex flex-col sm:flex-row gap-4">
                <a 
                  :href="telLink"
                  class="flex-1 inline-flex items-center justify-center px-6 py-3.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-all duration-200"
                >
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call Now
                </a>
                <a 
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex-1 inline-flex items-center justify-center px-6 py-3.5 text-sm font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-xl transition-all duration-200"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="h-[400px] w-full rounded-2xl overflow-hidden border border-stone-200 shadow-2xs">
              <iframe
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                class="w-full h-full"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-12 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6">
          <div>
            <span class="text-xl font-serif font-bold text-white tracking-tight">{{ business.title }}</span>
            <p class="text-sm text-stone-400 mt-1">Professional wedding and event planning in Islamabad.</p>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-6 text-sm">
            <a href="#about" class="hover:text-white transition-colors">About</a>
            <a href="#services" class="hover:text-white transition-colors">Services</a>
            <a href="#reviews" class="hover:text-white transition-colors">Reviews</a>
            <a href="#contact" class="hover:text-white transition-colors">Contact</a>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Office 316, Arcade Center, F-11 Markaz, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
