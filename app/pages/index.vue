<script setup lang="ts">
/**
 * General Roofing - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Data Normalization & Safety Helpers
const b = computed(() => live.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// 3. Derived Business Data
const businessName = computed(() => cleanString(b.value?.title) || 'General Roofing')
const category = computed(() => cleanString(b.value?.category) || 'Roofing contractor')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => cleanString(safeArray(b.value?.emails)[0]))
const website = computed(() => cleanString(b.value?.web_site))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// Location & Area (Paso Robles area based on coordinates)
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))
const hasLocation = computed(() => lat.value !== null && lng.value !== null)
const areaName = "Central Coast" // Derived from coordinates roughly

// Images
const heroImage = "https://images.unsplash.com/photo-1635424710928-0544e8512eea?auto=format&fit=crop&q=80&w=2000"
const businessImages = computed(() => safeArray(b.value?.images).filter(img => typeof img === 'string'))

// Reviews
const allReviews = computed(() => {
  const basic = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...basic, ...extended]
  // Deduplicate
  const seen = new Set()
  return combined.filter(r => {
    if (!r?.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return !!(r.text_original || r.text_translated || r.Description)
  })
})

const positiveReviews = computed(() => allReviews.value.filter(r => (r.Rating || r.rating_float || 0) >= 4).slice(0, 3))

// 4. Form State & Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const validateForm = () => {
  let isValid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) isValid = false
  return isValid
}

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  if (!validateForm()) return

  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const recipient = email.value || 'info@generalroofing.com'
  const subject = encodeURIComponent(`Enquiry from ${form.name.trim()} via the website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// 5. Lifecycle & Client-side logic
const today = ref('')
const isMounted = ref(false)

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  const handleEsc = (e: KeyboardEvent) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  }
  window.addEventListener('keydown', handleEsc)
  onUnmounted(() => window.removeEventListener('keydown', handleEsc))
})

// Navigation
const isMobileMenuOpen = ref(false)
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// 6. SEO & Schema
useSeoMeta({
  title: `${businessName.value} | Expert Roofing Contractor in Paso Robles`,
  description: `General Roofing provides professional roofing services including repairs and certifications. Serving the Paso Robles area with quality craftsmanship and reliable service.`,
  ogTitle: `${businessName.value} | Roofing Services`,
  ogDescription: `Expert roofing repairs and installations in the Central Coast. Contact us today for a quote.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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
    name: businessName.value,
    image: heroImage,
    telephone: phone.value,
    address: {
      addressLocality: 'Paso Robles',
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    geo: hasLocation.value ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: reviewCount.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 bg-white scroll-smooth" 
       style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900">
          {{ businessName }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="absolute top-20 left-0 w-full bg-white border-b border-slate-200 shadow-xl md:hidden">
          <div class="px-4 py-6 flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2 border-b border-slate-50 last:border-0">
              {{ link.label }}
            </a>
            <div class="pt-4 flex flex-col gap-3">
              <UButton v-if="phone" :to="`tel:${phone}`" block class="bg-(--brand) hover:bg-(--brand-dark) py-4">
                Call {{ phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center py-20 overflow-hidden">
        <!-- Hero Background -->
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Quality roofing repairs and installation"
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-slate-950/60 mix-blend-multiply"></div>
        </div>

        <div class="container mx-auto px-4 relative z-10">
          <div class="max-w-3xl">
            <UBadge variant="subtle" class="mb-6 bg-white/10 text-white backdrop-blur-md border-white/20 uppercase tracking-widest px-3 py-1">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold text-white mb-6 leading-[1.1] text-balance">
              Quality Roofing You Can Trust.
            </h1>
            <p class="text-lg md:text-xl text-slate-200 mb-10 max-w-xl leading-relaxed text-pretty">
              Professional roofing services in the Central Coast. From minor leaks to full roof certifications, we ensure your home stays protected year-round.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 px-8 text-lg">
                <UIcon name="i-lucide-phone" class="mr-2" />
                Call for a Quote
              </UButton>
              <UButton href="#contact" variant="outline" size="xl" class="h-14 px-8 text-lg border-white text-white hover:bg-white hover:text-slate-900 transition-all">
                Send Message
              </UButton>
            </div>
            
            <div v-if="rating && reviewCount" class="mt-12 flex items-center gap-4 text-white">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(rating) ? 'i-lucide-star-filled' : 'i-lucide-star'" class="size-5" />
              </div>
              <span class="font-medium">{{ rating }} / 5 rating</span>
              <span class="text-slate-300">from {{ reviewCount }} customers</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-slate-50 border-y border-slate-200">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 uppercase tracking-wider mb-1">Status</p>
              <p class="text-lg font-bold text-slate-900 flex items-center justify-center md:justify-start gap-2">
                <span class="size-2 rounded-full bg-green-500"></span>
                Active Service
              </p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 uppercase tracking-wider mb-1">Location</p>
              <p class="text-lg font-bold text-slate-900">{{ areaName }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm text-slate-500 uppercase tracking-wider mb-1">Response</p>
              <p class="text-lg font-bold text-slate-900">Local Experts</p>
            </div>
            <div class="text-center md:text-left" v-if="phone">
              <p class="text-sm text-slate-500 uppercase tracking-wider mb-1">Contact</p>
              <p class="text-lg font-bold text-slate-900">{{ phone }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider mb-6">
                <UIcon name="i-lucide-home" class="size-4" />
                Who We Are
              </div>
              <h2 class="text-3xl md:text-4xl font-bold mb-6 text-slate-900">Expert Roofing Solutions Since 2022</h2>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p>
                  General Roofing is a dedicated roofing contractor serving homeowners across the Central Coast. We specialize in providing reliable, long-lasting roofing solutions that give you peace of mind.
                </p>
                <p>
                  Whether you're dealing with a sudden leak, need a structural repair, or require a professional roof certification for a real estate transaction, our team brings the experience and focus on detail needed for the job.
                </p>
                <ul class="space-y-3 pt-4">
                  <li v-for="item in ['Licensed and local experts', 'Specialized in repairs and maintenance', 'Detailed roof certifications available', 'Committed to timely project completion']" :key="item" class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-600 shrink-0 mt-0.5" />
                    <span>{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="relative group">
              <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  src="https://images.unsplash.com/photo-1615873966503-9020117abc73?auto=format&fit=crop&q=80&w=1000" 
                  alt="Roofing inspection" 
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                  loading="lazy"
                  decoding="async"
                />
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border border-slate-100 max-w-xs hidden lg:block">
                <div class="flex items-center gap-4 mb-4">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Guaranteed Quality</p>
                    <p class="text-sm text-slate-500">Service you can rely on</p>
                  </div>
                </div>
                <p class="text-sm text-slate-600 italic">"On time and on budget. Very happy with their service so far."</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-950 text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-(--brand-dark) opacity-10 blur-3xl rounded-full"></div>
        <div class="container mx-auto px-4 relative z-10">
          <div class="max-w-2xl mb-16">
            <p class="text-(--brand-soft) font-bold uppercase tracking-widest text-sm mb-4">What We Do</p>
            <h2 class="text-3xl md:text-5xl font-bold mb-6">Complete Roofing Services</h2>
            <p class="text-slate-400 text-lg">We handle everything from minor repairs to complex roof maintenance for residential properties.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Roof Repairs', icon: 'i-lucide-hammer', desc: 'Expert patching and structural repairs for all types of roofing materials to stop leaks fast.' },
              { title: 'Roof Certifications', icon: 'i-lucide-file-text', desc: 'Detailed inspections and official certifications for homeowners and real estate transactions.' },
              { title: 'Leak Detection', icon: 'i-lucide-droplets', desc: 'Precision scanning and identification of water entry points to prevent internal water damage.' },
              { title: 'Maintenance', icon: 'i-lucide-wrench', desc: 'Preventative care to extend the life of your roof and catch small issues before they become expensive.' },
              { title: 'Emergency Service', icon: 'i-lucide-clock', desc: 'Swift response when your home is compromised by storm damage or sudden roof failure.' },
              { title: 'Gutters & Drainage', icon: 'i-lucide-arrow-down', desc: 'Ensuring your roofing system properly directs water away from your foundation.' }
            ]" :key="idx" class="p-8 rounded-2xl bg-slate-900/50 border border-slate-800 hover:border-slate-700 hover:bg-slate-900 transition-all group">
              <div class="size-14 rounded-xl bg-slate-800 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="container mx-auto px-4">
          <div class="flex flex-col md:flex-row gap-16">
            <div class="md:w-1/3">
              <h2 class="text-3xl font-bold mb-6">Why Homeowners Trust General Roofing</h2>
              <p class="text-slate-600 mb-8">Building a roof is about more than just shingles—it's about protecting your biggest investment.</p>
              <UButton href="#contact" size="lg" class="bg-(--brand) text-white font-bold h-12 px-6">
                Work With Us
              </UButton>
            </div>
            <div class="md:w-2/3 grid sm:grid-cols-2 gap-8">
              <div v-for="item in [
                { title: 'Central Coast Local', desc: 'We know the unique weather patterns and housing styles of our area.', icon: 'i-lucide-map-pin' },
                { title: 'Transparency', desc: 'Upfront pricing and honest assessments. No hidden fees or surprises.', icon: 'i-lucide-eye' },
                { title: 'Expert Crew', desc: 'Dedicated professionals who treat your home with total respect.', icon: 'i-lucide-users' },
                { title: 'Quality Materials', desc: 'We only use industry-proven materials to ensure maximum durability.', icon: 'i-lucide-gem' }
              ]" :key="item.title" class="flex gap-4">
                <div class="shrink-0 size-10 rounded-lg bg-slate-50 flex items-center justify-center">
                  <UIcon :name="item.icon" class="size-6 text-slate-700" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 mb-2">{{ item.title }}</h4>
                  <p class="text-slate-600 text-sm leading-relaxed">{{ item.desc }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" v-if="positiveReviews.length > 0" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">What Our Clients Say</h2>
            <div class="flex items-center justify-center gap-2 mb-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star-filled" class="size-6" />
              </div>
              <span class="text-2xl font-bold">{{ rating }}</span>
              <span class="text-slate-500">Average Rating</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in positiveReviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :placeholder="review.Name?.[0]" class="ring-2 ring-slate-50" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">Verified Client</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= (review.Rating || 0) ? 'i-lucide-star-filled' : 'i-lucide-star'" class="size-4" />
              </div>
              <p class="text-slate-600 italic leading-relaxed mb-6 grow">
                "{{ review.text_original || review.Description }}"
              </p>
              <p class="text-xs text-slate-400 uppercase tracking-widest font-semibold">
                {{ review.When }}
              </p>
            </div>
          </div>
          
          <div v-if="b.reviews_link" class="text-center mt-12">
            <UButton :to="b.reviews_link" variant="ghost" color="neutral" class="text-slate-600 hover:text-slate-900 font-semibold underline underline-offset-4">
              Read all Google reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="py-20 bg-(--brand)">
        <div class="container mx-auto px-4 text-center text-white">
          <h2 class="text-3xl md:text-5xl font-bold mb-8">Ready to Start Your Project?</h2>
          <p class="text-xl text-slate-300 mb-10 max-w-2xl mx-auto">Get a professional assessment and quote from our local team today.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-6">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="h-16 px-10 text-xl font-bold bg-white text-slate-900 hover:bg-slate-100">
              <UIcon name="i-lucide-phone" class="mr-2" />
              {{ phone }}
            </UButton>
            <UButton href="#contact" variant="outline" size="xl" class="h-16 px-10 text-xl font-bold border-white/30 text-white hover:bg-white/10">
              Send Enquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div>
              <h2 class="text-3xl font-bold mb-8 text-slate-900">Get In Touch</h2>
              <p class="text-lg text-slate-600 mb-12">
                Have questions about your roof? Whether you're in Paso Robles, San Luis Obispo, or anywhere in between, we're here to help.
              </p>

              <div class="space-y-8">
                <div v-if="phone" class="flex gap-6">
                  <div class="size-14 rounded-full bg-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-slate-700" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-wider mb-1">Call Us</p>
                    <a :href="`tel:${phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="email" class="flex gap-6">
                  <div class="size-14 rounded-full bg-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-slate-700" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-wider mb-1">Email Us</p>
                    <a :href="`mailto:${email}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ email }}</a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-14 rounded-full bg-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-slate-700" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-wider mb-1">Service Area</p>
                    <p class="text-xl font-bold text-slate-900">Paso Robles & Central Coast, CA</p>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div v-if="hasLocation" class="mt-12 rounded-2xl overflow-hidden shadow-lg border border-slate-100 aspect-video">
                <iframe
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/view?key=&center=${lat},${lng}&zoom=14`"
                ></iframe>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-slate-50 p-8 md:p-12 rounded-3xl border border-slate-200">
              <h3 class="text-2xl font-bold mb-4 text-slate-900">Send an Online Enquiry</h3>
              <p class="text-slate-600 mb-8">This form opens your email app with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      v-model="form.name"
                      type="text" 
                      id="name" 
                      required 
                      maxlength="100"
                      class="w-full h-12 px-4 rounded-xl bg-white border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-none transition-all"
                      :class="{'border-red-500': formErrors.name}"
                    />
                    <p v-if="formErrors.name" class="text-xs text-red-600">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      v-model="form.email"
                      type="email" 
                      id="email" 
                      required 
                      maxlength="254"
                      class="w-full h-12 px-4 rounded-xl bg-white border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-none transition-all"
                      :class="{'border-red-500': formErrors.email}"
                    />
                    <p v-if="formErrors.email" class="text-xs text-red-600">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone"
                    type="tel" 
                    id="tel" 
                    maxlength="30"
                    class="w-full h-12 px-4 rounded-xl bg-white border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-none transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea 
                    v-model="form.message"
                    id="message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full p-4 rounded-xl bg-white border border-slate-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-none transition-all resize-none"
                    :class="{'border-red-500': formErrors.message}"
                  ></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-600">{{ formErrors.message }}</p>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 font-bold text-lg"
                  :loading="formStatus === 'sending'"
                >
                  Prepare Email Message
                </UButton>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="formStatus === 'success'" class="p-6 bg-green-50 border border-green-200 rounded-xl text-green-900" aria-live="polite">
                    <p class="font-bold mb-2 flex items-center gap-2">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                      Success! Your email app should have opened.
                    </p>
                    <p class="text-sm">If it did not open, please copy your message and send it directly to <span class="font-bold">{{ email || 'info@generalroofing.com' }}</span>.</p>
                  </div>
                </Transition>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-12">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="lg:col-span-1">
            <h4 class="text-2xl font-bold mb-6 tracking-tight">{{ businessName }}</h4>
            <p class="text-slate-400 leading-relaxed mb-8">
              Expert roofing services for residential homes in Paso Robles and the surrounding Central Coast area. Quality repairs and honest service.
            </p>
            <div class="flex gap-4">
              <!-- Placeholder social icons only if real URLs existed, but none in JSON. Avoiding invention. -->
            </div>
          </div>
          
          <div>
            <p class="font-bold text-slate-100 uppercase tracking-widest text-xs mb-6">Explore</p>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <p class="font-bold text-slate-100 uppercase tracking-widest text-xs mb-6">Contact Info</p>
            <ul class="space-y-4">
              <li v-if="phone" class="flex items-center gap-3 text-slate-400">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                {{ phone }}
              </li>
              <li v-if="email" class="flex items-center gap-3 text-slate-400">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0" />
                {{ email }}
              </li>
              <li class="flex items-start gap-3 text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-1" />
                Paso Robles, CA
              </li>
            </ul>
          </div>

          <div>
            <p class="font-bold text-slate-100 uppercase tracking-widest text-xs mb-6">Availability</p>
            <p class="text-slate-400 leading-relaxed">
              Available Monday through Friday for scheduling and quotes. Reach out via phone or email for current availability.
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <!-- No privacy links provided -->
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phone || hasLocation" class="fixed bottom-0 left-0 w-full z-50 md:hidden bg-white border-t border-slate-200 p-3 pb-[calc(12px+env(safe-area-inset-bottom))] flex gap-3 shadow-[0_-8px_30px_rgb(0,0,0,0.12)]">
      <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="h-14 bg-(--brand) text-white grow font-bold">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton v-if="hasLocation" :to="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`" target="_blank" size="xl" variant="outline" class="h-14 border-slate-200 text-slate-900 font-bold px-6">
        <UIcon name="i-lucide-navigation" />
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

/* Custom smooth scroll offset for sticky header */
html {
  scroll-behavior: smooth;
  scroll-padding-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
</style>
