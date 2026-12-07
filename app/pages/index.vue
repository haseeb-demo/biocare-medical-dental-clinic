<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Biocare Medical & Dental Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Medical Center')
const bizPhone = computed(() => cleanString(b.value?.phone) || '')
const bizAddress = computed(() => cleanString(b.value?.address) || '')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizCountry = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')
const bizImages = computed(() => safeArray<{ title?: string; image?: string }>(b.value?.images))
const bizReviews = computed(() => safeArray<any>(b.value?.user_reviews))
const bizOpenHours = computed(() => (b.value?.open_hours && typeof b.value.open_hours === 'object' ? b.value.open_hours : {}))

const pageTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const pageDescription = computed(() => `Professional medical and dental care services in ${bizCity.value}, ${bizCountry}. Contact us or visit our clinic today.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: pageTitle.value,
  meta: [
    { name: 'description', content: pageDescription.value }
  ]
})

useSeoMeta({
  title: pageTitle.value,
  description: pageDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDescription.value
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
  defineWebPage({
    name: pageTitle.value
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    name: bizTitle.value,
    image: bizThumbnail.value || undefined,
    telephone: bizPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || bizAddress.value,
      addressLocality: bizCity.value,
      addressRegion: cleanString(b.value?.complete_address?.state) || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: bizCountry.value
    }
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || undefined
    const d = new Date()
    currentDay.value = days[d.getDay()]
  } catch {
    currentDay.value = ''
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const businessEmail = cleanString(b.value?.emails?.[0]) || 'info@biocareclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open email application. Please contact us directly via phone or email.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-cyan-100 selection:text-cyan-900 font-sans">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-cyan-900 text-white flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-cyan-800 transition-colors">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-semibold text-stone-900 block leading-tight text-base sm:text-lg">{{ bizTitle }}</span>
            <span class="text-xs text-stone-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-stone-900 transition-colors">Gallery</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-stone-900 transition-colors">Location</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#faq" class="hover:text-stone-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium bg-stone-100 text-stone-900 hover:bg-stone-200 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2 text-stone-600" />
            {{ bizPhone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium bg-cyan-900 text-white hover:bg-cyan-800 transition-colors shadow-xs">
            Contact Us
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-stone-700 hover:bg-stone-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#gallery" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#hours" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#reviews" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#faq" class="block py-2 text-stone-700 font-medium hover:text-stone-900" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-stone-100 text-stone-900">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            {{ bizPhone }}
          </a>
          <a href="#contact" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-cyan-900 text-white" @click="mobileMenuOpen = false">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-stone-50 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-cyan-50 border border-cyan-100 text-cyan-900 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-plus" class="w-4 h-4 text-cyan-700" />
                Trusted {{ bizCategory }} in {{ bizCity }}
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ bizTitle }}
              </h1>
              
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-pretty font-normal">
                Dedicated professional healthcare services providing reliable medical and dental care tailored to your well-being in {{ bizCity }}.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-cyan-900 text-white hover:bg-cyan-800 transition-colors shadow-sm">
                  Book an Appointment
                </a>
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-white text-stone-900 border border-stone-300 hover:bg-stone-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2 text-stone-600" />
                  Call Clinic
                </a>
              </div>

              <div v-if="b?.review_rating" class="pt-6 flex items-center gap-4 border-t border-stone-200/80">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div>
                  <div class="text-sm font-bold text-stone-900">
                    {{ b.review_rating }}.0 Rating
                    <span v-if="b?.review_count" class="text-stone-500 font-normal">({{ b.review_count }} verified review)</span>
                  </div>
                  <p class="text-xs text-stone-500">Based on patient feedback and ratings</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative">
                <div class="absolute -inset-4 bg-cyan-100/50 rounded-3xl -z-10 blur-xl"></div>
                <div class="aspect-[4/3] sm:aspect-[1/1] rounded-3xl overflow-hidden bg-stone-200 border border-stone-200 shadow-xl">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    fetchpriority="high"
                    loading="eager"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center text-stone-400 bg-stone-100 p-6 text-center">
                    <UIcon name="i-lucide-building-2" class="w-16 h-16 mb-2 text-stone-300" />
                    <span class="text-sm font-medium">{{ bizTitle }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider block">Location</span>
                <span class="text-sm font-bold text-stone-900 mt-1 block line-clamp-2">{{ bizCity }}</span>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider block">Availability</span>
                <span class="text-sm font-bold text-stone-900 mt-1 block">Open Daily 11 AM - 10 PM</span>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                <UIcon name="i-lucide-award" class="w-6 h-6" />
              </div>
              <div>
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider block">Care Standard</span>
                <span class="text-sm font-bold text-stone-900 mt-1 block">Professional Medical & Dental</span>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                <UIcon name="i-lucide-phone-call" class="w-6 h-6" />
              </div>
              <div>
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider block">Direct Line</span>
                <span class="text-sm font-bold text-stone-900 mt-1 block">{{ bizPhone || 'Available' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">About Our Clinic</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Committed to your health and wellness
              </h2>
              <p class="text-stone-600 text-base leading-relaxed text-pretty">
                {{ cleanString(b?.description) || `${bizTitle} is an established medical center located in ${bizCity}, offering professional care and specialized medical and dental services to patients in the community.` }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-cyan-100 text-cyan-900 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Comprehensive Medical & Dental Care</h3>
                    <p class="text-sm text-stone-600">Professional attention delivered with care and accuracy.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-cyan-100 text-cyan-900 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Convenient Daily Hours</h3>
                    <p class="text-sm text-stone-600">Open seven days a week from 11 AM to 10 PM to accommodate your schedule.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-cyan-100 text-cyan-900 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Accessible Location</h3>
                    <p class="text-sm text-stone-600">Easily accessible in {{ bizCity }}.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-stone-100 border border-stone-200">
                    <img 
                      v-if="bizImages[0]?.image" 
                      :src="bizImages[0].image" 
                      alt="Clinic interior or service" 
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                      <UIcon name="i-lucide-image" class="w-10 h-10" />
                    </div>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-stone-100 border border-stone-200">
                    <img 
                      v-if="bizImages[1]?.image" 
                      :src="bizImages[1].image" 
                      alt="Medical facility" 
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                      <UIcon name="i-lucide-image" class="w-10 h-10" />
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Our Specialties</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Professional Healthcare Services
            </h2>
            <p class="text-stone-600 text-base">
              Dedicated medical and dental services provided with care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="p-8 rounded-2xl bg-white border border-stone-200/80 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-100 text-cyan-900 flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Medical Center Services</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                General medical consultations, health evaluations, and primary patient care managed with professional attention.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-white border border-stone-200/80 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-100 text-cyan-900 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Dental Care Services</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional dental check-ups, oral hygiene maintenance, and treatments to ensure a healthy smile.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="bizImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Visual Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Clinic Views & Facility
            </h2>
            <p class="text-stone-600 text-base">
              Take a look inside our clean and professional environment.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-2 gap-6 max-w-4xl mx-auto">
            <div v-for="(img, idx) in bizImages" :key="idx" class="aspect-[4/3] rounded-2xl overflow-hidden bg-stone-100 border border-stone-200 shadow-xs">
              <img 
                :src="img.image" 
                :alt="img.title || `${bizTitle} photo ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected reviews
            </h2>
            <p class="text-stone-600 text-base">
              Read what patients have to say about their experience.
            </p>
          </div>

          <div v-if="bizReviews.length > 0" class="grid grid-cols-1 md:grid-cols-1 gap-6 max-w-2xl mx-auto">
            <div v-for="(rev, idx) in bizReviews" :key="rev.review_id || idx" class="p-8 rounded-2xl bg-white border border-stone-200/80 shadow-xs space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-cyan-100 text-cyan-900 font-bold flex items-center justify-center overflow-hidden">
                    <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name || 'Patient'" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                    <span v-else>{{ (rev.Name || 'P').charAt(0) }}</span>
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-sm sm:text-base">{{ rev.Name || 'Patient' }}</h3>
                    <span class="text-xs text-stone-500">{{ rev.When || 'Verified review' }}</span>
                  </div>
                </div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
              </div>
              <p class="text-stone-700 text-sm sm:text-base italic">
                "{{ rev.text_original || rev.Description || rev.text_translated }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-8">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-base">
              Visit us during our regular operating hours.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-stone-50 border border-stone-200/80 rounded-2xl p-6 sm:p-8 shadow-xs">
            <div class="divide-y divide-stone-200">
              <div 
                v-for="(times, day) in bizOpenHours" 
                :key="day" 
                class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'font-bold text-cyan-900 bg-cyan-50/50 px-3 rounded-lg': currentDay === day }"
              >
                <span class="font-medium text-stone-800">{{ day }}</span>
                <span class="text-stone-600">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="bizAddress" id="location" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Location
            </h2>
            <p class="text-stone-600 text-base">
              Conveniently located in {{ bizCity }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center max-w-5xl mx-auto">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs">
              <div class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-stone-900 mb-1">Clinic Address</h3>
                  <p class="text-stone-600 text-sm leading-relaxed">{{ bizAddress }}</p>
                </div>
              </div>

              <div v-if="bizPhone" class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-stone-900 mb-1">Phone Number</h3>
                  <a :href="`tel:${bizPhone}`" class="text-stone-600 text-sm hover:text-stone-900">{{ bizPhone }}</a>
                </div>
              </div>

              <div class="pt-4 border-t border-stone-200">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-cyan-900 text-white hover:bg-cyan-800 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="w-4 h-4 mr-2" />
                  View on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-[16/10] rounded-2xl overflow-hidden bg-stone-200 border border-stone-200 shadow-xs">
                <iframe
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-stone-100 text-stone-400 p-6">
                  <UIcon name="i-lucide-map" class="w-12 h-12 mb-2 text-stone-300" />
                  <span class="text-sm font-medium">Map view available via external links</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-base">
              Find answers regarding our clinic hours, location, and services.
            </p>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200/80 transition-colors">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                We are open every day of the week (Monday through Sunday) from 11:00 AM to 10:00 PM.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200/80 transition-colors">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>Where is {{ bizTitle }} located?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                Our clinic is located at {{ bizAddress || `${bizCity}, ${bizCountry}` }}. You can check our location section for exact map directions.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200/80 transition-colors">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>How can I contact the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                You can reach us directly by phone at {{ bizPhone || 'our listed contact number' }} or by using the contact form on this page.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200/80 transition-colors">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                We provide professional medical and dental center services tailored to patient care and well-being.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold text-cyan-800 uppercase tracking-wider block">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Contact Us
            </h2>
            <p class="text-stone-600 text-base">
              Send us an enquiry or visit our clinic today.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-5xl mx-auto">
            <div class="lg:col-span-5 space-y-6">
              <div class="p-8 rounded-2xl bg-white border border-stone-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Contact Information</h3>
                
                <div v-if="bizPhone" class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-stone-500 uppercase block">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-stone-900 font-medium hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>

                <div v-if="bizAddress" class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-stone-500 uppercase block">Address</span>
                    <span class="text-stone-900 font-medium text-sm">{{ bizAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-cyan-100 text-cyan-900">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-stone-500 uppercase block">Hours</span>
                    <span class="text-stone-900 font-medium text-sm">Open Daily 11 AM - 10 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="p-8 rounded-2xl bg-white border border-stone-200/80 shadow-xs">
                <form class="space-y-6" @submit.prevent="handleContactSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input id="website-input" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-stone-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-900 focus:border-cyan-900 text-stone-900 text-sm"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-stone-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-900 focus:border-cyan-900 text-stone-900 text-sm"
                      placeholder="Enter your email"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-stone-900">Phone Number (Optional)</label>
                    <input 
                      id="contact-phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-900 focus:border-cyan-900 text-stone-900 text-sm"
                      placeholder="Enter your phone number"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-stone-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="contact-message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-cyan-900 focus:border-cyan-900 text-stone-900 text-sm"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-800 text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm" aria-live="polite">
                    Your email app should have opened with your message ready. If it did not, please contact us directly at {{ bizPhone || 'our phone number' }}.
                  </div>

                  <div>
                    <button 
                      type="submit"
                      class="w-full inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-medium bg-cyan-900 text-white hover:bg-cyan-800 transition-colors shadow-xs min-h-[44px]"
                    >
                      Send Message via Email App
                    </button>
                    <p class="mt-2 text-xs text-stone-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-cyan-800 text-white flex items-center justify-center font-bold text-lg">
                {{ bizTitle.charAt(0) }}
              </div>
              <span class="font-semibold text-white text-lg">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm">
              Professional medical and dental center providing quality healthcare and support services in {{ bizCity }}.
            </p>
          </div>

          <div>
            <h4 class="font-semibold text-white text-sm mb-4 uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-semibold text-white text-sm mb-4 uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li v-if="bizAddress" class="text-stone-400">{{ bizAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">{{ bizCategory }} in {{ bizCity }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        v-if="bizPhone" 
        :href="`tel:${bizPhone}`" 
        class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-stone-100 text-stone-900 border border-stone-200"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
        Call Clinic
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-cyan-900 text-white shadow-xs"
      >
        Contact Us
      </a>
    </div>
  </div>
</template>
