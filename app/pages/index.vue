<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Business Data Mapping & Normalization ---
const b = computed(() => {
  const data = live.value || {
    title: 'General Roofing',
    category: 'Roofing contractor',
    phone: '(559) 394-8208',
    latitude: 35.6995454,
    longitude: -120.26911,
    review_rating: 3,
    review_count: 2,
    user_reviews: []
  }
  return data
})

// Helper for strings
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

// Helper for arrays
function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Helper for coordinates
function isValidCoord(val: unknown): boolean {
  return typeof val === 'number' && Number.isFinite(val)
}

const businessName = computed(() => cleanString(b.value?.title) || 'General Roofing')
const category = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const phone = computed(() => cleanString(b.value?.phone))
const rating = computed(() => typeof b.value?.review_rating === 'number' ? b.value.review_rating : null)
const reviewsCount = computed(() => typeof b.value?.review_count === 'number' ? b.value.review_count : 0)

// --- Navigation State ---
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Date & Time ---
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

// --- SEO & Meta ---
const description = computed(() => {
  const loc = b.value?.complete_address?.city || 'the area'
  return `Professional ${category.value} services in ${loc}. Providing roof repairs, certifications, and reliable roofing solutions for your home.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | ${category.value}`,
  description: description.value,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || ''
    },
    geo: isValidCoord(b.value?.latitude) ? {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    } : undefined,
    telephone: phone.value,
    image: 'https://images.unsplash.com/photo-1635424710928-0544e8512eea?auto=format&fit=crop&q=80&w=1200',
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewsCount.value
    } : undefined
  })
])

// --- Dynamic Content Helpers ---
const reviews = computed(() => {
  const all = [...safeArray(b.value?.user_reviews || []), ...safeArray(b.value?.user_reviews_extended || [])]
  const unique = Array.from(new Map(all.map(r => [r.review_id, r])).values())
  return unique.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (isValidCoord(lat) && isValidCoord(lng)) {
    return `https://www.google.com/maps?q=${lat},${lng}&output=embed`
  }
  return null
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (isValidCoord(lat) && isValidCoord(lng)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return b.value?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessName.value)}`
})

// Branding configuration
const brandColor = 'bg-[#1e293b]' // Slate blue
const brandText = 'text-[#1e293b]'
const brandSoft = 'bg-slate-50'
const brandHover = 'hover:bg-slate-900'

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-slate-200" :style="{
    '--brand': '#1e293b',
    '--brand-dark': '#0f172a',
    '--brand-soft': '#f8fafc',
    '--brand-ink': '#1e293b'
  }">
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
            <span class="p-1.5 bg-slate-900 text-white rounded">
              <UIcon name="i-lucide-shield-check" class="size-6 shrink-0" />
            </span>
            {{ businessName }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">Services</a>
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">About</a>
          <a v-if="reviews.length > 0" href="#reviews" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">Contact</a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-slate-900 text-white px-5 py-2.5 rounded-full font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <div v-show="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 p-4 space-y-4 absolute w-full shadow-lg">
        <a @click="closeMenu" href="#services" class="block py-2 text-base font-medium text-slate-600">Services</a>
        <a @click="closeMenu" href="#about" class="block py-2 text-base font-medium text-slate-600">About</a>
        <a @click="closeMenu" v-if="reviews.length > 0" href="#reviews" class="block py-2 text-base font-medium text-slate-600">Reviews</a>
        <a @click="closeMenu" href="#contact" class="block py-2 text-base font-medium text-slate-600">Contact</a>
        <UButton v-if="phone" :to="`tel:${phone}`" block class="bg-slate-900 text-white rounded-lg py-3">
          Call Now
        </UButton>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 overflow-hidden min-h-[80vh] flex items-center">
        <div class="absolute inset-0 opacity-40">
          <img 
            src="https://images.unsplash.com/photo-1635424710928-0544e8512eea?auto=format&fit=crop&q=80&w=1920" 
            alt="New roof installation" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/40 to-transparent"></div>
        </div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32">
          <div class="max-w-3xl">
            <UBadge v-if="category" color="white" variant="subtle" class="mb-4 uppercase tracking-widest text-xs font-bold bg-white/10 text-white border-white/20">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-white tracking-tight text-balance mb-6 leading-tight">
              Expert Roofing Services You Can Trust
            </h1>
            <p class="text-lg sm:text-xl text-slate-200 mb-10 max-w-2xl text-pretty leading-relaxed">
              From minor repairs to comprehensive roof certifications, General Roofing provides professional craftsmanship and reliable protection for your home.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-white text-slate-900 font-bold px-8 py-4 rounded-lg shadow-xl hover:bg-slate-100">
                Get a Free Estimate
              </UButton>
              <UButton href="#services" variant="outline" size="xl" class="text-white border-white/30 hover:bg-white/10 px-8 py-4 rounded-lg backdrop-blur-sm">
                View Our Services
              </UButton>
            </div>
            
            <div v-if="rating" class="mt-10 flex items-center gap-4 text-white/90">
              <div class="flex items-center">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                  class="size-5" :class="i <= Math.round(rating) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-600'" />
              </div>
              <span class="text-sm font-medium">Rated {{ rating }}/5 by local customers</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 py-8">
            <div class="text-center">
              <div class="text-2xl font-bold text-slate-900">{{ rating || '3.0' }}</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Average Rating</div>
            </div>
            <div class="text-center border-l border-slate-100">
              <div class="text-2xl font-bold text-slate-900">{{ reviewsCount || '2' }}</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Verified Reviews</div>
            </div>
            <div class="text-center border-l border-slate-100">
              <div class="text-2xl font-bold text-slate-900">
                <UIcon name="i-lucide-map-pin" class="size-6 inline-block mb-1 text-slate-400" />
              </div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Central CA</div>
            </div>
            <div class="text-center border-l border-slate-100">
              <div class="text-2xl font-bold text-slate-900">
                <UIcon name="i-lucide-clock" class="size-6 inline-block mb-1 text-slate-400" />
              </div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Call for Hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8 tracking-tight">Your Local Roofing Specialists</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we understand that your roof is the most critical protective layer of your property. Our team is dedicated to providing honest, high-quality roofing solutions tailored to the unique needs of local homeowners.
                </p>
                <p>
                  Specializing in both residential repairs and professional certifications, we focus on integrity and transparency. Whether you are dealing with a sudden leak or need a professional assessment for a property transaction, we are here to provide expert guidance.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="item in ['Reliable Repair Services', 'Professional Roof Certifications', 'Transparent Estimates', 'Expert Assessments']" :key="item" class="flex items-center gap-3">
                    <div class="bg-slate-100 p-1 rounded-full">
                      <UIcon name="i-lucide-check" class="size-5 text-slate-900" />
                    </div>
                    <span class="font-medium text-slate-900">{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1516156008625-3a9d6067fab5?auto=format&fit=crop&q=80&w=1000" 
                  alt="Architectural roof detail" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-8 -left-8 bg-white p-6 rounded-xl shadow-xl hidden md:block max-w-xs border border-slate-100">
                <p class="text-sm font-medium text-slate-600 italic">"On time and on budget. I got roof repairs with a 2 year roof cert... very happy with their service so far."</p>
                <div class="mt-3 text-xs font-bold text-slate-900">— Ray K., Local Client</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4 tracking-tight">Professional Roofing Services</h2>
            <p class="text-lg text-slate-600">We offer specialized services to ensure your roof remains in peak condition and meets all regulatory standards.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-slate-900 text-white rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Precision Repairs</h3>
              <p class="text-slate-600 leading-relaxed mb-6"> From tile replacement to addressing complex leaks, we provide durable repairs that extend the life of your roof.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Leak Detection & Stop</li>
                <li>• Shingle & Tile Repair</li>
                <li>• Flashing Reinforcement</li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-slate-900 text-white rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scroll-text" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Roof Certification</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Providing standard 2-year certifications for real estate transactions or personal peace of mind and insurance compliance.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Full System Inspection</li>
                <li>• Compliance Documentation</li>
                <li>• Longevity Assessment</li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-slate-900 text-white rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-clipboard-check" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Routine Inspections</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Preventative maintenance through thorough annual or seasonal inspections to catch potential issues before they become costly.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Storm Damage Checks</li>
                <li>• Debris Removal</li>
                <li>• Gutter Assessments</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4 tracking-tight">Selected Client Feedback</h2>
              <p class="text-lg text-slate-600">Hear directly from those who have trusted us with their roofing needs.</p>
            </div>
            <div v-if="rating" class="flex flex-col items-center md:items-end">
              <div class="text-4xl font-bold text-slate-900">{{ rating }}</div>
              <div class="flex gap-1 my-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                  class="size-5" :class="i <= Math.round(rating) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" />
              </div>
              <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Based on Google Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100 font-bold" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Customer' }}</div>
                  <div class="text-sm text-slate-400">{{ review.When || 'Recently' }}</div>
                </div>
                <div class="ml-auto flex gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                    class="size-4" :class="i <= (review.Rating || 5) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-100'" />
                </div>
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic grow mb-6">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div class="text-xs text-slate-400 flex items-center gap-2">
                <UIcon name="i-lucide-external-link" class="size-3" />
                Originally posted on {{ review.source || 'Google' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid Section -->
      <section class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl sm:text-5xl font-bold mb-6 tracking-tight">Need a Roof Certification or Repair?</h2>
          <p class="text-xl text-slate-300 mb-10 max-w-2xl mx-auto">Contact us today for a professional assessment and an honest estimate from our experienced team.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-white text-slate-900 font-bold px-10 py-4 rounded-full shadow-lg">
              Call {{ phone }}
            </UButton>
            <UButton href="#contact" variant="outline" size="xl" class="text-white border-white/30 hover:bg-white/10 px-10 py-4 rounded-full">
              Location & Details
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8 tracking-tight">Get In Touch</h2>
              <p class="text-lg text-slate-600 mb-12">We are ready to assist with your roofing inquiries. Call us directly or visit our service location for more information.</p>
              
              <div class="space-y-8">
                <div v-if="phone" class="flex gap-6">
                  <div class="size-12 bg-slate-100 text-slate-900 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us</h4>
                    <a :href="`tel:${phone}`" class="text-2xl font-bold text-slate-900 hover:text-slate-600 transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="isValidCoord(b.latitude)" class="flex gap-6">
                  <div class="size-12 bg-slate-100 text-slate-900 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Service Area</h4>
                    <p class="text-lg font-medium text-slate-900">
                      Located in Central California area. 
                    </p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 mt-2 text-sm font-bold text-slate-600 hover:underline">
                      Get Directions <UIcon name="i-lucide-arrow-right" class="size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-slate-100 text-slate-900 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-calendar" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Business Hours</h4>
                    <p class="text-lg font-medium text-slate-900">Please call for availability and scheduling.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div v-if="mapUrl" class="h-[400px] lg:h-full min-h-[400px] rounded-2xl overflow-hidden shadow-inner border border-slate-100 relative group">
              <iframe
                :src="mapUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="absolute inset-0"
              ></iframe>
            </div>
            <div v-else class="bg-slate-50 rounded-2xl border border-slate-100 flex flex-col items-center justify-center p-12 text-center">
               <UIcon name="i-lucide-hard-hat" class="size-16 text-slate-300 mb-4" />
               <h3 class="text-xl font-bold text-slate-900 mb-2">Service Information</h3>
               <p class="text-slate-500">Contact us directly for location details and service area confirmation.</p>
               <UButton v-if="phone" :to="`tel:${phone}`" class="mt-6 bg-slate-900 text-white px-8 py-3 rounded-full">Call Now</UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-32 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-lg font-bold text-slate-900">What is a 2-year roof certification?</h3>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                A 2-year roof certification is a professional document stating that the roof is currently leak-free and has a life expectancy of at least two years. It's frequently used in real estate transactions to provide buyers and lenders with security.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-lg font-bold text-slate-900">How long does a roof repair usually take?</h3>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Minor repairs can often be completed in a few hours. Larger repairs depend on the extent of the damage and weather conditions. We aim to complete every repair on time and on budget.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-lg font-bold text-slate-900">What areas do you serve?</h3>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We are a local contractor serving Central California. Please call us to confirm if we provide service in your specific neighborhood or town.
              </p>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <div class="text-xl font-bold text-slate-900 mb-4">{{ businessName }}</div>
            <p class="text-slate-500 max-w-sm leading-relaxed mb-6">
              Expert roofing repairs and certifications. Dedicated to protecting your home with professional craftsmanship and reliable service in Central California.
            </p>
            <div v-if="phone" class="flex items-center gap-2 text-slate-900 font-bold">
              <UIcon name="i-lucide-phone" class="size-5" />
              {{ phone }}
            </div>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-4">Quick Links</h4>
            <ul class="space-y-2 text-slate-500">
              <li><a href="#services" class="hover:text-slate-900">Services</a></li>
              <li><a href="#about" class="hover:text-slate-900">About Us</a></li>
              <li><a href="#reviews" class="hover:text-slate-900">Reviews</a></li>
              <li><a href="#contact" class="hover:text-slate-900">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-4">Service Area</h4>
            <ul class="space-y-2 text-slate-500">
              <li>Paso Robles Area</li>
              <li>San Miguel</li>
              <li>Central Coast</li>
              <li>Surrounding Counties</li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4">
          <div class="text-sm text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </div>
          <div class="flex gap-6 text-sm text-slate-400">
             <span v-if="category">{{ category }}</span>
             <span v-if="rating" class="flex items-center gap-1">
               <UIcon name="i-lucide-star" class="size-3 fill-slate-300" />
               {{ rating }}/5 Rating
             </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-8px_20px_-10px_rgba(0,0,0,0.1)]">
      <div class="flex gap-4">
        <UButton :to="`tel:${phone}`" block size="lg" class="grow bg-slate-900 text-white font-bold rounded-xl py-4 flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone-call" class="size-5" />
          Call Now
        </UButton>
        <UButton :to="directionsUrl" target="_blank" variant="outline" size="lg" class="grow border-slate-200 text-slate-900 font-bold rounded-xl py-4 flex items-center justify-center gap-2">
          <UIcon name="i-lucide-map" class="size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions for smoother navigation */
.scroll-smooth {
  scroll-behavior: smooth;
}

summary::-webkit-details-marker {
  display: none;
}
</style>
