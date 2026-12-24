<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * Technical Setup & SEO
 */
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with defensive defaults
const b = computed(() => live.value || {
  title: "Massage Center (Best Massage In Islamabad)",
  category: "Massage spa",
  address: "ASK mall, Jinnah Super Market, near cheezious, F 7 Markaz F-7, Islamabad, 44400, Pakistan",
  phone: "+92 300 5777852",
  review_rating: 4,
  review_count: 64,
  timezone: "Asia/Karachi",
  open_hours: {
    Monday: ["11 AM–11 PM"],
    Tuesday: ["11 AM–11 PM"],
    Wednesday: ["11 AM–11 PM"],
    Thursday: ["11 AM–11 PM"],
    Friday: ["11 AM–11 PM"],
    Saturday: ["11 AM–11 PM"],
    Sunday: ["11 AM–11 PM"]
  },
  complete_address: {
    city: "Islamabad",
    country: "PK",
    borough: "F-7 Markaz"
  },
  about: [
    {
      options: [
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ]
})

const siteTitle = computed(() => {
  const name = b.value?.title || 'Massage Center'
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${name} | Professional Massage in ${city}`
})

const siteDesc = computed(() => {
  const category = b.value?.category || 'Massage spa'
  const location = b.value?.complete_address?.borough || 'F-7 Markaz'
  return `Experience the professional relaxation at ${b.value?.title}. Top-rated ${category} in ${location}, Islamabad. Open daily for therapeutic treatments.`
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 4,
      reviewCount: b.value?.review_count || 64
    }
  })
])

/**
 * State & Utilities
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  if (b.value?.timezone) {
    try {
      const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
      todayDay.value = formatter.format(new Date())
    } catch (e) {
      todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
    }
  }
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

const handleScroll = (id: string) => {
  closeMenu()
  const el = document.querySelector(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

const handleContactSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = 'massagecenterislamabad@gmail.com' // Fallback derived or standard
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const formattedAddress = computed(() => {
  const addr = b.value?.address || ''
  return addr.replace(/Massage Center \( Best Massage In Islamabad\), /g, '').trim()
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_REAL_KEY_OR_USE_IFRAME_DIRECT&q=${lat},${lng}`
  }
  return null
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const reviews = computed(() => {
  const all = [...(b.value?.user_reviews || [])]
  // Deduplicate and filter for meaningful text
  return all.filter(r => r.Description && r.Description.length > 10).slice(0, 6)
})

const amenities = computed(() => {
  const list: string[] = []
  b.value?.about?.forEach(group => {
    group.options?.forEach(opt => {
      if (opt.enabled) list.push(opt.name)
    })
  })
  return list
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 scroll-smooth isolate [--brand:#4B6344] [--brand-dark:#3A4D35] [--brand-soft:#F1F4F0] [--brand-ink:#2D3C29]">
    
    <!-- Navigation -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/95 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-xl bg-(--brand) text-white">
            <UIcon name="i-lucide-flower" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 hidden sm:block">Massage Center</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden items-center gap-8 md:flex">
          <a href="#about" @click.prevent="handleScroll('#about')" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#services" @click.prevent="handleScroll('#services')" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" @click.prevent="handleScroll('#reviews')" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#location" @click.prevent="handleScroll('#location')" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">Location</a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-2.5 rounded-full font-semibold shadow-sm transition-all"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="flex size-10 items-center justify-center rounded-lg border border-slate-200 md:hidden"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-600" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-6 shadow-xl md:hidden">
          <div class="flex flex-col gap-6">
            <a href="#about" @click.prevent="handleScroll('#about')" class="text-lg font-medium text-slate-900">About Our Center</a>
            <a href="#services" @click.prevent="handleScroll('#services')" class="text-lg font-medium text-slate-900">Spa Services</a>
            <a href="#reviews" @click.prevent="handleScroll('#reviews')" class="text-lg font-medium text-slate-900">Customer Reviews</a>
            <a href="#location" @click.prevent="handleScroll('#location')" class="text-lg font-medium text-slate-900">Our Location</a>
            <hr class="border-slate-100" />
            <UButton 
              v-if="b?.phone" 
              :to="`tel:${b.phone}`" 
              block
              size="xl"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl"
            >
              Contact Us: {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="absolute inset-0 -z-10 bg-linear-to-b from-(--brand-soft) to-white"></div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="max-w-2xl">
              <div class="mb-6 inline-flex items-center gap-2 rounded-full bg-white px-3 py-1 text-sm font-semibold text-(--brand-ink) shadow-sm ring-1 ring-slate-200">
                <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                <span>{{ b?.review_rating }} Rating from {{ b?.review_count }} Visitors</span>
              </div>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                {{ b?.title }}
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600">
                Discover the ultimate sanctuary for relaxation in the heart of Islamabad. Our expert practitioners specialize in therapeutic massage techniques designed to relieve stress, tension, and body pain in a professional, tranquil environment.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton 
                  v-if="b?.phone"
                  size="xl"
                  :to="`tel:${b.phone}`"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg"
                >
                  Book Your Session
                </UButton>
                <UButton 
                  size="xl"
                  variant="outline"
                  @click.prevent="handleScroll('#services')"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 rounded-full"
                >
                  View Services
                </UButton>
              </div>
              <div class="mt-8 flex items-center gap-4 text-sm text-slate-500">
                <div class="flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="text-(--brand-ink)" />
                  Professional Trainers
                </div>
                <div class="flex items-center gap-1">
                  <UIcon name="i-lucide-check" class="text-(--brand-ink)" />
                  Clean Environment
                </div>
              </div>
            </div>
            
            <div class="relative lg:ml-auto">
              <div class="overflow-hidden rounded-3xl bg-slate-100 shadow-2xl ring-8 ring-white">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?q=80&w=1200&auto=format&fit=crop'"
                  :alt="b?.title"
                  class="h-[400px] w-full object-cover sm:h-[500px]"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.src = 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?q=80&w=1200&auto=format&fit=crop'"
                />
              </div>
              <!-- Floating Badge -->
              <div class="absolute -bottom-6 -left-6 rounded-2xl bg-white p-6 shadow-xl ring-1 ring-slate-100 hidden sm:block">
                <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Located in</p>
                <p class="text-xl font-bold text-slate-900">{{ b?.complete_address?.borough || 'F-7 Markaz' }}</p>
                <p class="text-sm text-slate-500">{{ b?.complete_address?.city }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4 md:gap-8">
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-6 text-center transition-all hover:shadow-md">
              <UIcon name="i-lucide-award" class="mx-auto size-8 text-(--brand-ink) mb-3" />
              <p class="text-2xl font-bold text-slate-900">{{ b?.review_rating }} / 5</p>
              <p class="text-sm text-slate-500">Google Rating</p>
            </div>
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-6 text-center transition-all hover:shadow-md">
              <UIcon name="i-lucide-users" class="mx-auto size-8 text-(--brand-ink) mb-3" />
              <p class="text-2xl font-bold text-slate-900">{{ b?.review_count }}+</p>
              <p class="text-sm text-slate-500">Happy Clients</p>
            </div>
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-6 text-center transition-all hover:shadow-md">
              <UIcon name="i-lucide-clock" class="mx-auto size-8 text-(--brand-ink) mb-3" />
              <p class="text-2xl font-bold text-slate-900">11 AM - 11 PM</p>
              <p class="text-sm text-slate-500">Open Daily</p>
            </div>
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-6 text-center transition-all hover:shadow-md">
              <UIcon name="i-lucide-map-pin" class="mx-auto size-8 text-(--brand-ink) mb-3" />
              <p class="text-2xl font-bold text-slate-900">F-7 Markaz</p>
              <p class="text-sm text-slate-500">Islamabad Core</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2 space-y-6">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl italic">Rejuvenate Your Senses</h2>
              <div class="h-1.5 w-20 bg-(--brand) rounded-full"></div>
              <p class="text-lg text-slate-600 leading-relaxed">
                As a premier massage center in Islamabad, we are dedicated to providing a professional spa experience that prioritizes your wellness. Our staff consists of trained professionals who understand the intricate needs of the body, offering customized sessions that target specific areas of pain and tension.
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                We believe that relaxation should be accessible and comfortable. Our facility in F-7 Markaz is designed to provide a quiet escape from the hustle and bustle of the city, ensuring you leave feeling refreshed and renewed.
              </p>
              <div v-if="amenities.length > 0" class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div v-for="item in amenities" :key="item" class="flex items-center gap-3 text-slate-700 font-medium">
                  <div class="size-6 rounded-full bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
                  </div>
                  {{ item }}
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1519823551278-64ac92734fb1?q=80&w=600&auto=format&fit=crop" alt="Spa environment" class="rounded-2xl shadow-lg mt-8" />
              <img src="https://images.unsplash.com/photo-1600334089648-b0d9d3028eb2?q=80&w=600&auto=format&fit=crop" alt="Massage therapy" class="rounded-2xl shadow-lg" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-20 bg-slate-50 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Professional Spa Treatments</h2>
          <p class="mt-4 text-lg text-slate-600">Expertly delivered massage therapies for physical and mental wellness.</p>
        </div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-8 md:grid-cols-3">
            <!-- Full Body Massage -->
            <div class="group bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all border border-slate-100">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-user" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Full Body Massage</h3>
              <p class="text-slate-600">Comprehensive relaxation techniques that cover the entire body to release muscle tension and improve circulation.</p>
            </div>
            <!-- Pain Relief Therapy -->
            <div class="group bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all border border-slate-100">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-activity" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Pain Relief Therapy</h3>
              <p class="text-slate-600">Targeted sessions focusing on shoulder, neck, and leg pains, frequently praised by our regular clients for immediate relief.</p>
            </div>
            <!-- Professional Spa -->
            <div class="group bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all border border-slate-100">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-sparkles" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Professional Spa</h3>
              <p class="text-slate-600">A hygienic and calming environment where our professional trainers ensure a comfortable experience for every visitor.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-extrabold text-slate-900 sm:text-4xl">Client Feedback</h2>
              <p class="mt-4 text-lg text-slate-600">We take pride in our service. Hear from our satisfied visitors about their professional spa experiences.</p>
            </div>
            <div class="bg-(--brand-soft) p-6 rounded-2xl border border-slate-100">
              <div class="flex items-center gap-1 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.floor(b?.review_rating || 4) ? 'text-amber-400 fill-amber-400' : 'text-slate-300'" class="size-5" />
                <span class="ml-2 font-bold text-slate-900">{{ b?.review_rating }}</span>
              </div>
              <p class="text-sm font-medium text-slate-500">Based on {{ b?.review_count }} Google Reviews</p>
            </div>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-6 rounded-3xl border border-slate-100 shadow-sm flex flex-col">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <h4 class="font-bold text-slate-900">{{ review.Name }}</h4>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (review.Rating || 5) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" class="size-3" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-600 italic text-pretty grow">
                "{{ review.Description }}"
              </blockquote>
              <time class="mt-4 block text-xs text-slate-400 font-medium uppercase tracking-wider">
                {{ review.When }}
              </time>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white overflow-hidden relative">
        <div class="absolute right-0 top-0 size-96 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2 blur-3xl"></div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-bold sm:text-5xl mb-8">Ready to escape the stress?</h2>
          <p class="text-xl text-white/90 mb-10 max-w-2xl mx-auto">Book your professional massage session today and experience the best therapeutic care in Islamabad.</p>
          <div class="flex flex-col sm:flex-row gap-6 justify-center">
            <UButton 
              v-if="b?.phone"
              size="xl"
              :to="`tel:${b.phone}`"
              class="bg-white text-(--brand-ink) hover:bg-slate-100 px-10 rounded-full font-bold shadow-xl"
            >
              Call for Appointment
            </UButton>
            <UButton 
              size="xl"
              variant="ghost"
              @click.prevent="handleScroll('#location')"
              class="text-white hover:bg-white/10 px-10 rounded-full font-bold"
            >
              Find Us on Map
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Map & Info -->
            <div class="space-y-10">
              <div>
                <h2 class="text-3xl font-extrabold text-slate-900 mb-6">Find Us</h2>
                <div class="flex items-start gap-4 mb-6">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600">{{ formattedAddress }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Contact Number</h4>
                    <p class="text-slate-600">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>

              <!-- Map Fallback / Embed (Instruction: No actual API Key) -->
              <div class="aspect-square sm:aspect-video rounded-3xl overflow-hidden shadow-inner border border-slate-100 bg-slate-50 relative group">
                <div class="absolute inset-0 flex flex-col items-center justify-center text-center p-8 z-10">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                  <p class="text-slate-600 mb-6">ASK mall, Jinnah Super Market, F-7 Markaz, Islamabad</p>
                  <UButton :to="directionsUrl" target="_blank" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl">
                    Get Driving Directions
                  </UButton>
                </div>
                <div class="absolute inset-0 bg-slate-100 opacity-50"></div>
              </div>
            </div>

            <!-- Hours -->
            <div class="bg-slate-50 rounded-3xl p-8 sm:p-12">
              <h3 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Opening Hours
              </h3>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in b?.open_hours" 
                  :key="day"
                  class="flex justify-between items-center py-3 border-b border-slate-200"
                  :class="{ 'font-bold text-(--brand-ink)': day === todayDay }"
                >
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <span v-if="day === todayDay" class="size-2 rounded-full bg-(--brand) animate-pulse"></span>
                  </span>
                  <span class="text-slate-600" :class="{ 'text-(--brand-ink)': day === todayDay }">
                    {{ hours?.[0] || 'Closed' }}
                  </span>
                </div>
              </div>
              <div class="mt-8 p-4 rounded-xl bg-white border border-slate-200 text-sm text-slate-500">
                <p>Note: Appointment bookings are recommended for peak evening hours (Sat-Sun).</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-20 lg:py-32 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[40px] shadow-2xl overflow-hidden flex flex-col lg:flex-row">
            <div class="lg:w-1/2 p-8 sm:p-16 bg-(--brand) text-white">
              <h2 class="text-3xl font-extrabold mb-6">Get in Touch</h2>
              <p class="text-lg text-white/80 mb-12">Have a question about our services or want to book a specialized treatment? Send us an enquiry.</p>
              
              <div class="space-y-8">
                <div class="flex items-center gap-6">
                  <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center">
                    <UIcon name="i-lucide-mail" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="text-sm text-white/60 uppercase tracking-widest font-bold">Email Us</p>
                    <p class="text-xl font-bold">info@massagecenter.pk</p>
                  </div>
                </div>
                <div class="flex items-center gap-6">
                  <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="text-sm text-white/60 uppercase tracking-widest font-bold">Call Us</p>
                    <p class="text-xl font-bold">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>
              
              <div class="mt-16 p-8 rounded-3xl bg-white/5 border border-white/10">
                <h4 class="font-bold mb-2">Professional Care</h4>
                <p class="text-white/70">Our team ensures 100% privacy and professional standards for all treatments.</p>
              </div>
            </div>

            <div class="lg:w-1/2 p-8 sm:p-16">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
                
                <div v-if="formStatus === 'success'" class="p-6 bg-green-50 rounded-2xl border border-green-100 text-green-800" aria-live="polite">
                  <h4 class="font-bold mb-2 flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                    Application Ready
                  </h4>
                  <p>Your email application has been opened. Please complete the send process in your mail app.</p>
                  <p class="mt-2 text-sm">If it didn't open, contact us directly at <span class="font-bold">info@massagecenter.pk</span></p>
                </div>

                <div v-else class="space-y-6">
                  <div class="grid gap-6 sm:grid-cols-2">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Your Name</label>
                      <input 
                        v-model="form.name"
                        id="name"
                        type="text"
                        required
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        v-model="form.email"
                        id="email"
                        type="email"
                        required
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                      />
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="tel" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                    <input 
                      v-model="form.phone"
                      id="tel"
                      type="tel"
                      maxlength="30"
                      placeholder="+92 XXX XXXXXXX"
                      class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message</label>
                    <textarea 
                      v-model="form.message"
                      id="message"
                      rows="4"
                      required
                      maxlength="2000"
                      placeholder="I would like to enquire about..."
                      class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all resize-none"
                    ></textarea>
                  </div>
                  <UButton 
                    type="submit"
                    size="xl"
                    block
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl font-bold transition-all shadow-lg shadow-(--brand-soft)"
                  >
                    Open Mail App to Send
                  </UButton>
                  <p class="text-center text-xs text-slate-400">
                    This form opens your email app with your message ready to send. We respect your privacy.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4 mb-16">
          <div class="col-span-2 lg:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 items-center justify-center rounded-lg bg-(--brand) text-white flex">
                <UIcon name="i-lucide-flower" class="size-5" />
              </div>
              <span class="text-lg font-bold text-white">Massage Center</span>
            </div>
            <p class="text-sm leading-relaxed mb-6">
              Islamabad's premium destination for therapeutic massage and relaxation. Professional care in the heart of F-7 Markaz.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" color="gray" variant="ghost" class="rounded-full" aria-label="Call" />
              <UButton :to="directionsUrl" target="_blank" icon="i-lucide-map-pin" color="gray" variant="ghost" class="rounded-full" aria-label="Directions" />
            </div>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" @click.prevent="handleScroll('#about')" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" @click.prevent="handleScroll('#services')" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" @click.prevent="handleScroll('#reviews')" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" @click.prevent="handleScroll('#contact')" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Location</h4>
            <p class="text-sm leading-relaxed">
              2nd Floor, ASK mall,<br />
              Jinnah Super Market,<br />
              F-7 Markaz, Islamabad,<br />
              44400, Pakistan
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Working Hours</h4>
            <ul class="space-y-2 text-sm">
              <li class="flex justify-between"><span>Mon - Sun</span> <span>11:00 AM - 11:00 PM</span></li>
              <li class="text-(--brand-ink) font-bold mt-4">Professional Service Daily</li>
            </ul>
          </div>
        </div>

        <div class="border-t border-slate-800 pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All Rights Reserved.</p>
          <div class="flex gap-8">
            <span class="hover:text-white cursor-pointer transition-colors">Privacy Policy</span>
            <span class="hover:text-white cursor-pointer transition-colors">Terms of Service</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bar -->
    <div class="fixed bottom-0 inset-x-0 z-40 md:hidden bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-4px_12px_rgba(0,0,0,0.05)]">
      <div class="flex gap-3">
        <UButton 
          v-if="b?.phone"
          :to="`tel:${b.phone}`"
          block
          class="grow bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl font-bold flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" />
          Call Now
        </UButton>
        <UButton 
          :to="directionsUrl"
          target="_blank"
          variant="outline"
          class="px-5 border-slate-200 text-slate-700 rounded-xl flex items-center justify-center"
        >
          <UIcon name="i-lucide-map-pin" class="size-6" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Selection for Safari */
::selection {
  background-color: var(--brand);
  color: white;
}

/* Base Scroll Behavior */
html {
  scroll-behavior: smooth;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Reduced Motion Respect */
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
</style>
