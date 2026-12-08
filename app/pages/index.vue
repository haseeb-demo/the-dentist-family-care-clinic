<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Cleaners & helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'The Dentist Family Care Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const bizCategories = computed(() => safeArray<string>(b.value?.categories).map(cleanString).filter(Boolean))
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 300 9138006')
const bizAddress = computed(() => cleanString(b.value?.address) || 'Block 8 Clifton, Karachi, Pakistan')
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))
const bizImages = computed(() => safeArray<string>(b.value?.images).map(cleanString).filter(Boolean))
const bizReviews = computed(() => safeArray<any>(b.value?.user_reviews))
const bizHours = computed(() => (b.value?.open_hours && typeof b.value.open_hours === 'object' ? b.value.open_hours : {}))

const fullAddress = computed(() => b.value?.complete_address || {})
const cityStr = computed(() => cleanString(fullAddress.value?.city) || 'Karachi')
const boroughStr = computed(() => cleanString(fullAddress.value?.borough) || 'Block 8 Clifton')

const latitude = computed(() => safeNumber(b.value?.latitude) ?? 24.8349562)
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 67.0358531)

// SEO & Metadata
const seoTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${cityStr.value}`)
const seoDescription = computed(() => `Professional dental care, cosmetic dentistry, orthodontics, and surgery at ${bizTitle.value} in ${boroughStr.value}, ${cityStr.value}. Book your visit today.`)

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Required Open Graph Images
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

import { defineLocalBusiness, defineWebSite, defineWebPage, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineWebSite({
    name: bizTitle
  }),
  defineWebPage({
    name: seoTitle,
    description: seoDescription
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: bizTitle,
    image: bizThumbnail.value || undefined,
    telephone: bizPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(fullAddress.value?.street) || bizAddress.value,
      addressLocality: cityStr.value,
      addressRegion: cleanString(fullAddress.value?.state) || undefined,
      postalCode: cleanString(fullAddress.value?.postal_code) || '75600',
      addressCountry: cleanString(fullAddress.value?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: '$$',
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '16:00',
        closes: '22:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: '5.0',
      reviewCount: String(b.value?.review_count || 7)
    }
  })
])

// Mobile Nav State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Today's Hours Highlight
const todayName = ref('')
const todayTimeStr = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  const dayStr = days[d.getDay()]
  todayName.value = dayStr
  const hoursObj = bizHours.value
  if (hoursObj && hoursObj[dayStr]) {
    const val = hoursObj[dayStr]
    if (Array.isArray(val) && val[0]) {
      todayTimeStr.value = val[0]
    } else if (typeof val === 'string') {
      todayTimeStr.value = val
    }
  }
})

// Contact Form State
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  if (formWebsite.value) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const nameClean = cleanString(formName.value)
  const emailClean = cleanString(formEmail.value)
  const messageClean = cleanString(formMessage.value)

  if (!nameClean) {
    formErrorMsg.value = 'Please enter your name.'
    formStatus.value = 'error'
    return
  }
  if (!emailClean || !emailClean.includes('@') || !emailClean.includes('.')) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!messageClean) {
    formErrorMsg.value = 'Please enter your message.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@thedentistfamilycare.com' // fallback or general inquiry
  const subject = encodeURIComponent(`Enquiry from ${nameClean} via website`)
  const body = encodeURIComponent(
    `Name: ${nameClean}\nEmail: ${emailClean}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${messageClean}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  setTimeout(() => {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  }, 400)
}

// Map embed URL
const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=15&output=embed`
})
const mapDirectionsUrl = computed(() => {
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress.value)}`
})

// FAQ items
const faqItems = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 4:00 PM to 10:00 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I book an appointment?',
    a: 'You can easily book an appointment by calling us directly at +92 300 9138006 or by sending us a message using our online contact form.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'We are conveniently located at Shop # B 3/2, Sand Heaven Apt., Opposite United King Baker’s, Teen Talwar, Block 8 Clifton, Karachi, Pakistan.'
  },
  {
    q: 'What dental treatments do you offer?',
    a: 'We provide comprehensive dental care including general dental checkups, cosmetic dentistry, dental implants periodontics, denture care, endodontics, oral and maxillofacial surgery, and orthodontics.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:p-4 focus:shadow-md focus:rounded-lg">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight text-neutral-900 block leading-none">
              {{ bizTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium mt-1 block">
              {{ bizCategory }} • {{ boroughStr }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`">
            <UButton color="neutral" variant="subtle" icon="i-lucide-phone" size="md" class="rounded-xl font-semibold">
              {{ bizPhone }}
            </UButton>
          </a>
          <a href="#contact">
            <UButton color="primary" variant="solid" size="md" class="rounded-xl font-semibold bg-(--brand) hover:bg-(--brand-dark) text-white shadow-xs">
              Book Appointment
            </UButton>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 py-6 space-y-4 shadow-lg animate-in fade-in slide-in-from-top-2 duration-200">
        <nav class="flex flex-col space-y-3 text-base font-medium text-neutral-800">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-neutral-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-neutral-50">Services</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-neutral-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-neutral-50">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-neutral-50">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-neutral-50">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" @click="closeMobileMenu" class="w-full">
            <UButton color="neutral" variant="subtle" icon="i-lucide-phone" block size="lg" class="rounded-xl">
              Call {{ bizPhone }}
            </UButton>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="w-full">
            <UButton color="primary" block size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white">
              Book Appointment
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-gradient-to-b from-(--brand-soft)/40 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-neutral-200 shadow-xs text-xs font-semibold text-(--brand)">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>5.0 Star Rated Dental Care in {{ boroughStr }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance">
                Your Family’s Smile, <span class="text-(--brand)">Cared For With Excellence</span>
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Welcome to {{ bizTitle }}. Offering expert dental clinic services, cosmetic dentistry, periodontics, and surgery in {{ boroughStr }}, {{ cityStr }}. Experience gentle, professional dental care tailored for your entire family.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact">
                  <UButton size="xl" class="rounded-2xl font-semibold bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 shadow-sm">
                    Book an Appointment
                  </UButton>
                </a>
                <a :href="`tel:${bizPhone}`">
                  <UButton size="xl" variant="outline" color="neutral" class="rounded-2xl font-semibold px-8 py-4 border-neutral-300">
                    <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
                    Call {{ bizPhone }}
                  </UButton>
                </a>
              </div>

              <div class="pt-6 border-t border-neutral-200/60 flex items-center gap-6 text-sm text-neutral-500 font-medium">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  <span class="font-bold text-neutral-900">5.0</span>
                  <span>({{ b?.review_count || 7 }} Google Reviews)</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-emerald-600" />
                  <span>Licensed Professionals</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ boroughStr }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-(--brand) to-cyan-200 opacity-20 blur-xl"></div>
                <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-white border border-neutral-100 aspect-4/3 sm:aspect-square flex items-center justify-center">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="flex flex-col items-center justify-center p-8 text-center bg-(--brand-soft)/55 w-full h-full text-(--brand)">
                    <UIcon name="i-lucide-stethoscope" class="size-20 mb-4 opacity-80" />
                    <span class="font-bold text-xl text-neutral-800">{{ bizTitle }}</span>
                    <span class="text-sm text-neutral-600 mt-1">Professional Dental & Oral Care</span>
                  </div>
                </div>

                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-neutral-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Open Today</span>
                    <span class="text-sm font-bold text-neutral-900">4:00 PM – 10:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-2xl bg-neutral-50/70 border border-neutral-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-500" />
              </div>
              <span class="text-2xl font-black text-neutral-900">5.0 / 5.0</span>
              <span class="text-xs text-neutral-500 font-medium mt-0.5">Patient Satisfaction</span>
            </div>

            <div class="p-4 rounded-2xl bg-neutral-50/70 border border-neutral-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-check-circle-2" class="size-5" />
              </div>
              <span class="text-2xl font-black text-neutral-900">7+</span>
              <span class="text-xs text-neutral-500 font-medium mt-0.5">Verified Reviews</span>
            </div>

            <div class="p-4 rounded-2xl bg-neutral-50/70 border border-neutral-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-base font-bold text-neutral-900 truncate max-w-full">{{ boroughStr }}</span>
              <span class="text-xs text-neutral-500 font-medium mt-0.5">{{ cityStr }}</span>
            </div>

            <div class="p-4 rounded-2xl bg-neutral-50/70 border border-neutral-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-base font-bold text-neutral-900">Mon – Sat</span>
              <span class="text-xs text-neutral-500 font-medium mt-0.5">4:00 PM – 10:00 PM</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                About Our Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Dedicated Family Dental Care in Clifton, Karachi
              </h2>

              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed">
                At {{ bizTitle }}, we pride ourselves on providing a clean, welcoming environment with professional and caring dental staff. Whether you need routine preventative care, restorative dentistry, or specialized surgical procedures, our clinic is equipped to handle your family's complete dental health needs.
              </p>

              <p class="text-neutral-600 leading-relaxed">
                Conveniently located at {{ bizAddress }}, our clinic offers flexible evening hours from 4:00 PM to 10:00 PM to accommodate your busy schedule.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-sm">Clean Environment</h3>
                    <p class="text-xs text-neutral-500 mt-0.5">Strict sterilization and hygiene protocols.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-sm">Caring Staff</h3>
                    <p class="text-xs text-neutral-500 mt-0.5">Gentle, patient-focused dental professionals.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-sm">Comprehensive Care</h3>
                    <p class="text-xs text-neutral-500 mt-0.5">From cleaning to complex oral surgery.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-sm">Evening Hours</h3>
                    <p class="text-xs text-neutral-500 mt-0.5">Open until 10 PM for your convenience.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-3xl p-8 border border-neutral-100 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Clinic Quick Information</h3>
                
                <ul class="space-y-4 text-sm text-neutral-700">
                  <li class="flex items-center gap-3 pb-3 border-b border-neutral-200/60">
                    <div class="size-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-map-pin" class="size-4" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 font-medium">Address</span>
                      <span class="font-semibold text-neutral-900">{{ bizAddress }}</span>
                    </div>
                  </li>

                  <li class="flex items-center gap-3 pb-3 border-b border-neutral-200/60">
                    <div class="size-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-phone" class="size-4" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 font-medium">Phone / Appointments</span>
                      <a :href="`tel:${bizPhone}`" class="font-semibold text-(--brand) hover:underline">{{ bizPhone }}</a>
                    </div>
                  </li>

                  <li class="flex items-center gap-3 pb-3 border-b border-neutral-200/60">
                    <div class="size-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-clock" class="size-4" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 font-medium">Operating Hours</span>
                      <span class="font-semibold text-neutral-900">Monday – Saturday: 4:00 PM – 10:00 PM</span>
                    </div>
                  </li>

                  <li class="flex items-center gap-3">
                    <div class="size-8 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-award" class="size-4" />
                    </div>
                    <div>
                      <span class="block text-xs text-neutral-400 font-medium">Rating</span>
                      <span class="font-semibold text-neutral-900">5.0 Stars (Based on Google Reviews)</span>
                    </div>
                  </li>
                </ul>

                <div class="pt-2">
                  <a href="#contact" class="block w-full">
                    <UButton block size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
                      Schedule a Visit
                    </UButton>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services & Specializations Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-neutral-200 text-(--brand) text-xs font-bold uppercase tracking-wider">
              Comprehensive Dental Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Expertise Across All Fields of Dentistry
            </h2>
            <p class="text-base sm:text-lg text-neutral-600">
              Our clinic offers a complete suite of specialized dental treatments to maintain, restore, and enhance your smile under one roof.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
            
            <div v-for="(cat, idx) in bizCategories" :key="idx" class="bg-white p-6 rounded-2xl border border-neutral-100 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900 mb-2">{{ cat }}</h3>
                <p class="text-sm text-neutral-500 leading-relaxed">
                  Professional {{ cat.toLowerCase() }} services delivered with expert precision and patient comfort in mind.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-neutral-100">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-xs font-bold text-(--brand) hover:underline">
                  <span>Enquire about this service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <!-- Fallback if categories array is empty -->
            <div v-if="!bizCategories.length" class="col-span-full text-center py-8 text-neutral-500">
              Dental clinic and general family care services.
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Trusted by Our Community for Exceptional Dental Care
              </h2>
              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed">
                Reviewers consistently highlight our caring doctors, well-maintained environment, and professional staff. We make your dental experience stress-free and comfortable.
              </p>
              <div class="pt-2">
                <a href="#contact">
                  <UButton size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
                    Book Your Consultation
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900">Caring Doctor</h3>
                <p class="text-sm text-neutral-500 leading-relaxed">
                  Patients frequently mention the compassionate, caring approach of our practitioners during procedures.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900">Clean Environment</h3>
                <p class="text-sm text-neutral-500 leading-relaxed">
                  A spotless clinic environment ensuring total hygiene, safety, and peace of mind for every visit.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-users" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900">Well-Trained Staff</h3>
                <p class="text-sm text-neutral-500 leading-relaxed">
                  Professional and courteous support staff ready to assist you from arrival through your recovery.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-thumbs-up" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-neutral-900">Highly Recommended</h3>
                <p class="text-sm text-neutral-500 leading-relaxed">
                  Consistently rated 5 stars by our patients for delivering superior dental experiences in Clifton.
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white text-balance">
            Ready for a Healthier, Brighter Smile?
          </h2>
          <p class="text-white/90 text-lg max-w-2xl mx-auto text-pretty">
            Contact {{ bizTitle }} today to schedule your family dental care appointment in Clifton, Karachi.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact">
              <UButton size="xl" color="neutral" class="rounded-2xl font-bold bg-white text-neutral-900 hover:bg-neutral-100 px-8 py-4 shadow-sm">
                Book Appointment Now
              </UButton>
            </a>
            <a :href="`tel:${bizPhone}`">
              <UButton size="xl" variant="outline" class="rounded-2xl font-bold border-white/40 text-white hover:bg-white/10 px-8 py-4">
                Call {{ bizPhone }}
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
              Patient Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Selected Reviews from Our Patients
            </h2>
            <p class="text-base sm:text-lg text-neutral-600">
              Read what our valued patients have to say about their experiences at {{ bizTitle }}.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            
            <div v-for="(rev, idx) in bizReviews" :key="idx" class="bg-neutral-50/80 p-6 rounded-2xl border border-neutral-100 flex flex-col justify-between space-y-4 shadow-xs">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400 font-medium">{{ rev.When || 'Recently' }}</span>
                </div>

                <p class="text-neutral-700 text-sm italic leading-relaxed">
                  "{{ cleanString(rev.text_original || rev.Description) || 'Best dental experience, highly recommended!' }}"
                </p>

                <!-- Owner Reply if any -->
                <div v-if="rev.reply_text_original" class="bg-white/80 p-3 rounded-xl border border-neutral-200/60 text-xs text-neutral-600">
                  <span class="font-bold text-neutral-900 block mb-0.5">Response from the owner:</span>
                  {{ rev.reply_text_original }}
                </div>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm uppercase shrink-0 overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="size-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (rev.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <h3 class="font-bold text-neutral-900 text-sm">{{ rev.Name || 'Verified Patient' }}</h3>
                  <span class="text-xs text-neutral-500 block">Google Review</span>
                </div>
              </div>
            </div>

            <div v-if="!bizReviews.length" class="col-span-full text-center py-12 text-neutral-500">
              No reviews available at the moment.
            </div>

          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-neutral-200 text-(--brand) text-xs font-bold uppercase tracking-wider">
              Schedule & Timing
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-base sm:text-lg text-neutral-600">
              Visit us during our weekly hours. Evening appointments available.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200/80 shadow-xs overflow-hidden p-6 sm:p-8">
            <div class="space-y-4">
              <div 
                v-for="(times, day) in bizHours" 
                :key="day" 
                class="flex items-center justify-between py-3 border-b border-neutral-100 last:border-0"
                :class="{ 'bg-(--brand-soft)/40 -mx-6 sm:-mx-8 px-6 sm:px-8 rounded-xl': todayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-bold text-neutral-900 text-base">{{ day }}</span>
                  <UBadge v-if="todayName === day" color="primary" variant="subtle" size="sm" class="rounded-md">Today</UBadge>
                </div>
                <div class="text-right font-medium">
                  <span v-if="Array.isArray(times) && times[0] && times[0].toLowerCase() !== 'closed'" class="text-(--brand)">
                    {{ times.join(', ') }}
                  </span>
                  <span v-else class="text-rose-500 font-semibold">
                    Closed
                  </span>
                </div>
              </div>

              <div v-if="!Object.keys(bizHours).length" class="text-center py-6 text-neutral-500">
                Opening hours information is currently unavailable.
              </div>
            </div>

            <div class="mt-8 pt-6 border-t border-neutral-100 flex flex-col sm:flex-row items-center justify-between gap-4">
              <div class="text-sm text-neutral-500">
                Need an urgent appointment? Call us directly.
              </div>
              <a :href="`tel:${bizPhone}`">
                <UButton color="primary" variant="solid" size="md" class="rounded-xl font-semibold bg-(--brand) hover:bg-(--brand-dark) text-white">
                  Call {{ bizPhone }}
                </UButton>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                Visit Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Conveniently Located in Clifton, Karachi
              </h2>
              <p class="text-base text-neutral-600 leading-relaxed">
                {{ bizAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-sm">Landmark</h3>
                    <p class="text-xs text-neutral-500 mt-0.5">Opposite United King Baker’s, Teen Talwar</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 text-sm">Phone</h3>
                    <a :href="`tel:${bizPhone}`" class="text-xs text-(--brand) font-semibold hover:underline mt-0.5 block">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer">
                  <UButton size="lg" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
                    <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                    Get Directions
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-neutral-200/80 shadow-md aspect-16/9 bg-neutral-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-neutral-200 text-(--brand) text-xs font-bold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base sm:text-lg text-neutral-600">
              Find answers to common questions about our clinic, hours, and dental services.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(item, idx) in faqItems" :key="idx" class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-neutral-900 text-base sm:text-lg list-none focus:outline-hidden">
                <span>{{ item.q }}</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 transition-transform shrink-0 ml-4">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm sm:text-base leading-relaxed pt-3 border-t border-neutral-100">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Book Your Appointment or Send an Enquiry
            </h2>
            <p class="text-base sm:text-lg text-neutral-600">
              Fill out the form below or reach us directly by phone. We are ready to assist you.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6 bg-neutral-50 p-8 rounded-3xl border border-neutral-100">
              <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
              <p class="text-sm text-neutral-600">
                Have questions about our dental services or want to schedule a consultation? Get in touch with us using any of the details below.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 font-medium block">Phone Number</span>
                    <a :href="`tel:${bizPhone}`" class="font-bold text-neutral-900 hover:text-(--brand) text-base">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 font-medium block">Clinic Address</span>
                    <span class="font-bold text-neutral-900 text-sm leading-relaxed block">{{ bizAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 font-medium block">Hours</span>
                    <span class="font-bold text-neutral-900 text-sm">Mon – Sat: 4:00 PM – 10:00 PM</span>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-neutral-200/60">
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="block w-full">
                  <UButton variant="outline" color="neutral" block size="lg" class="rounded-xl border-neutral-300 font-semibold">
                    Get Directions to Clinic
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input type="text" id="website-field" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formErrorMsg" class="p-4 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium border border-rose-100 flex items-center gap-2" role="alert">
                  <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0" />
                  <span>{{ formErrorMsg }}</span>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium border border-emerald-100 flex items-start gap-2" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="size-5 shrink-0 text-emerald-600 mt-0.5" />
                  <div>
                    <span class="font-bold block">Email application opened!</span>
                    <span>Your email app should have opened with your message ready. If it did not, please call us directly at {{ bizPhone }}.</span>
                  </div>
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-bold text-neutral-900">
                      Your Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-neutral-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-bold text-neutral-900">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-neutral-50/50"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-bold text-neutral-900">
                    Phone Number (Optional)
                  </label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-neutral-50/50"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-bold text-neutral-900">
                    Message <span class="text-rose-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know how we can help you with your dental care..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-neutral-50/50 resize-y"
                  ></textarea>
                </div>

                <div class="space-y-3 pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full h-12 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-70"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>

                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-neutral-800">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="font-bold text-white text-lg tracking-tight">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Professional dental care, cosmetic dentistry, and family oral surgery services in {{ boroughStr }}, {{ cityStr }}.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-white text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-white text-sm uppercase tracking-wider">Contact Details</h3>
            <ul class="space-y-2.5 text-sm">
              <li>
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>{{ bizPhone }}</span>
                </a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0 mt-0.5" />
                <span>{{ bizAddress }}</span>
              </li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-white text-sm uppercase tracking-wider">Clinic Hours</h3>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Monday – Saturday<br />
              <strong class="text-white">4:00 PM – 10:00 PM</strong><br />
              Sunday: <span class="text-rose-400">Closed</span>
            </p>
            <div class="pt-2">
              <a href="#contact">
                <UButton size="sm" class="rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
                  Book Appointment
                </UButton>
              </a>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>Professional Dental Clinic • Clifton, Karachi</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a :href="`tel:${bizPhone}`" class="flex-1">
        <UButton color="neutral" variant="subtle" block size="lg" icon="i-lucide-phone" class="rounded-xl font-semibold">
          Call Now
        </UButton>
      </a>
      <a href="#contact" class="flex-1">
        <UButton color="primary" block size="lg" class="rounded-xl font-semibold bg-(--brand) hover:bg-(--brand-dark) text-white">
          Book Visit
        </UButton>
      </a>
    </div>

  </div>
</template>
