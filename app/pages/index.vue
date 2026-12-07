<script setup lang="ts">
/**
 * DOX Clinical | Specialist Dental Practice - Landing Page
 * Built with Nuxt 4, Vue 3, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Helpers & Normalization ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'DOX Clinical',
    category: cleanString(data.category) || 'Dental clinic',
    categories: safeArray<string>(data.categories),
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    website: cleanString(data.web_site),
    address: cleanString(data.address),
    complete_address: data.complete_address || {},
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longitude) ?? safeNumber(data.longtitude),
    review_count: safeNumber(data.review_count),
    review_rating: safeNumber(data.review_rating),
    reviews: safeArray<any>(data.user_reviews),
    open_hours: data.open_hours || {},
    thumbnail: cleanString(data.thumbnail),
    images: safeArray<string>(data.images),
    timezone: cleanString(data.timezone) || 'Asia/Karachi'
  }
})

// --- SEO & Metadata ---
const locationSuffix = computed(() => {
  const city = cleanString(b.value.complete_address?.city)
  const borough = cleanString(b.value.complete_address?.borough)
  return borough ? `${borough}, ${city}` : city
})

const seoTitle = computed(() => `${b.value.title} | ${b.value.category}${locationSuffix.value ? ' in ' + locationSuffix.value : ''}`)
const seoDescription = computed(() => {
  if (b.value.description) return b.value.description
  return `Specialist dental practice in Karachi offering modern digital dentistry, intraoral scanning, and expert dental implants. Rated ${b.value.review_rating} stars by patients.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressCountry: b.value.complete_address?.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.review_rating,
    reviewCount: b.value.review_count,
    image: b.value.thumbnail
  })
])

// --- State & Interaction ---
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  // Use business timezone if possible, otherwise local
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(now)
  } catch {
    todayDay.value = days[now.getDay()]
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') mobileMenuOpen.value = false
  })
})

const closeMenu = () => { mobileMenuOpen.value = false }

// --- Gallery Logic ---
const galleryImages = computed(() => {
  const imgs: { url: string; alt: string; source: string }[] = []
  if (b.value.thumbnail) imgs.push({ url: b.value.thumbnail, alt: 'Clinic Exterior', source: 'Clinic' })
  b.value.images.forEach(url => imgs.push({ url, alt: 'Clinic Image', source: 'Clinic' }))
  
  // Add customer images from reviews
  b.value.reviews.forEach(rev => {
    safeArray<string>(rev.Images).forEach(imgUrl => {
      imgs.push({ url: imgUrl, alt: `Patient photo by ${rev.Name}`, source: 'Patient' })
    })
  })
  
  // Deduplicate by URL
  return imgs.filter((v, i, a) => a.findIndex(t => t.url === v.url) === i).slice(0, 9)
})

// --- Contact Form ---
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
  let valid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) valid = false
  return valid
}

const handleFormSubmit = () => {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via DOX Clinical Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:doxclinical@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const faqItems = [
  { label: 'What is digital dentistry?', content: 'Digital dentistry involves the use of advanced technology, like intraoral scanning and 3D imaging, to make dental procedures more accurate, efficient, and comfortable for patients compared to traditional methods.' },
  { label: 'Are you open on weekends?', content: 'We are open on Saturdays from 10:00 AM to 07:00 PM. We are closed on Sundays.' },
  { label: 'Do you handle complicated implant cases?', content: 'Yes, our specialist team, including Dr. Aurangzaib Kirmani, has extensive experience managing complex dental implant cases, including cases where previous implants may have been rejected.' },
  { label: 'Where is the clinic located?', content: 'We are located at Plot 40C, Street No. 4, Khalid Commercial Area, Phase 7 Ext, Karachi, Pakistan.' }
]
</script>

<template>
  <div class="min-h-dvh font-sans text-gray-900 selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:outline-hidden focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
              <UIcon name="i-lucide-stethoscope" class="size-6 text-white" />
            </div>
            <span class="text-xl font-bold tracking-tight text-gray-900 hidden sm:block">{{ b.title }}</span>
            <span class="text-xl font-bold tracking-tight text-gray-900 sm:hidden">DOX</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Location</a>
            <UButton to="#contact" color="cyan" variant="solid" class="rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark) text-white border-none shadow-sm">
              Book Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button 
              @click="mobileMenuOpen = !mobileMenuOpen"
              class="p-2 rounded-md text-gray-600 hover:bg-gray-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
              aria-label="Toggle menu"
              :aria-expanded="mobileMenuOpen"
            >
              <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Nav Dropdown -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a href="#about" @click="closeMenu" class="block px-3 py-4 text-base font-medium text-gray-700 hover:bg-gray-50 rounded-lg">About</a>
            <a href="#services" @click="closeMenu" class="block px-3 py-4 text-base font-medium text-gray-700 hover:bg-gray-50 rounded-lg">Services</a>
            <a href="#reviews" @click="closeMenu" class="block px-3 py-4 text-base font-medium text-gray-700 hover:bg-gray-50 rounded-lg">Reviews</a>
            <a href="#contact" @click="closeMenu" class="block px-3 py-4 text-base font-medium text-gray-700 hover:bg-gray-50 rounded-lg">Contact</a>
            <div class="pt-4">
              <UButton to="#contact" block size="lg" color="cyan" @click="closeMenu" class="bg-(--brand) text-white rounded-xl">
                Book Appointment
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-50 text-cyan-700 text-xs font-bold uppercase tracking-wider mb-6">
                <span class="flex size-2 rounded-full bg-cyan-500"></span>
                Specialist Dental Practice
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-gray-900 text-balance leading-tight mb-6">
                Precision Dentistry, <span class="text-(--brand)">Redefined.</span>
              </h1>
              <p class="text-lg sm:text-xl text-gray-600 text-pretty mb-10 max-w-2xl leading-relaxed">
                Experience the future of digital dentistry at Karachi's leading specialist practice. From advanced intraoral scanning to complex implants, we combine innovation with expert care.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg shadow-cyan-200">
                  Book an Evaluation
                </UButton>
                <UButton to="#services" variant="ghost" size="xl" color="gray" class="px-8 rounded-full">
                  Our Specialists
                </UButton>
              </div>

              <!-- Social Proof -->
              <div v-if="b.review_rating" class="mt-12 flex items-center gap-6">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-gray-100 flex items-center justify-center overflow-hidden">
                    <img :src="`https://api.dicebear.com/7.x/avataaars/svg?seed=${i}`" alt="" class="size-full" />
                  </div>
                </div>
                <div class="text-sm">
                  <div class="flex items-center gap-1 mb-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                    <span class="font-bold ml-1">{{ b.review_rating }}</span>
                  </div>
                  <p class="text-gray-500">Trusted by {{ b.review_count }}+ patients in Karachi</p>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="mt-16 lg:mt-0 lg:col-span-5 xl:col-span-6 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-gray-100 aspect-4/3 lg:aspect-square">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-cyan-500 to-cyan-700">
                  <UIcon name="i-lucide-stethoscope" class="size-32 text-white/20" />
                </div>
                <!-- Float Card -->
                <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-xl shadow-lg border border-white/20 flex items-center gap-4">
                  <div class="size-12 bg-cyan-100 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-microscope" class="size-6 text-cyan-700" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-900">Digital Scanning</p>
                    <p class="text-xs text-gray-500">Precision assessment in minutes</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 py-12 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">4.9/5</p>
              <p class="text-sm text-gray-500 mt-1">Patient Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">100%</p>
              <p class="text-sm text-gray-500 mt-1">Digital Workflow</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">Specialist</p>
              <p class="text-sm text-gray-500 mt-1">Led Practice</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">Phase 7</p>
              <p class="text-sm text-gray-500 mt-1">Location Karachi</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 mb-6">Pioneering Digital Dentistry in Karachi</h2>
            <p class="text-lg text-gray-600 leading-relaxed">
              DOX Clinical is not just a dental clinic; it's a specialist center where technology meets clinical excellence. We focus on digital dentistry to provide more accurate evaluations, faster treatments, and an overall seamless patient experience.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-white border border-gray-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-cyan-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scan" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold mb-3">Intraoral Scanning</h3>
              <p class="text-gray-600">Say goodbye to uncomfortable traditional molds. Our digital scanners capture precise 3D impressions of your teeth in seconds.</p>
            </div>
            <div class="p-8 rounded-2xl bg-white border border-gray-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-cyan-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-award" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold mb-3">Specialist Expertise</h3>
              <p class="text-gray-600">Led by specialists like Dr. Aurangzaib Kirmani, we manage complex cases from difficult implants to comprehensive oral rehabilitation.</p>
            </div>
            <div class="p-8 rounded-2xl bg-white border border-gray-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-cyan-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold mb-3">Patient-First Care</h3>
              <p class="text-gray-600">We believe in transparency. Our doctors explain every procedure with detailed pros and cons, ensuring you are comfortable with your plan.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-32 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold mb-4">Our Specialist Services</h2>
            <p class="text-gray-600">Comprehensive oral care delivered with precision and digital innovation.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in ['Dental Implants', 'Digital Scans', 'Oral Evaluations', 'Deep Cleaning', 'Oral Rehabilitation', 'Specialist Consultation', 'Crowns & Bridges', 'Preventive Care']" :key="service" class="bg-white p-6 rounded-xl shadow-xs flex items-center gap-4">
              <div class="size-3 rounded-full bg-(--brand) shrink-0"></div>
              <span class="font-medium text-gray-800">{{ service }}</span>
            </div>
          </div>

          <!-- Feature Highlight from Review -->
          <div class="mt-20 bg-(--brand-ink) rounded-3xl overflow-hidden shadow-xl lg:flex items-stretch">
            <div class="lg:w-1/2 p-12 lg:p-20 flex flex-col justify-center">
              <h3 class="text-3xl font-bold text-white mb-6">A Global Reputation</h3>
              <p class="text-cyan-100 text-lg leading-relaxed mb-8">
                Patients travel from as far as the UK to receive treatment at DOX Clinical. Our systematic approach and commitment to digital innovation have made us a destination for those seeking exceptional dental outcomes.
              </p>
              <UButton to="#contact" variant="solid" color="white" size="xl" class="self-start rounded-full px-8 text-(--brand-ink) font-bold">
                Get Directions
              </UButton>
            </div>
            <div class="lg:w-1/2 relative min-h-80 bg-gray-800">
              <img 
                v-if="galleryImages[1]" 
                :src="galleryImages[1].url" 
                class="absolute inset-0 w-full h-full object-cover opacity-80" 
                alt="Clinic innovation"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 flex items-center justify-center p-8 bg-black/30">
                <div class="text-center">
                  <UIcon name="i-lucide-plane" class="size-16 text-white mb-4 mx-auto opacity-50" />
                  <p class="text-white font-medium italic">"Came from the UK to get my dental treatment done. Would recommend 100%!"</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <h2 class="text-3xl font-bold">Innovation in Sight</h2>
              <p class="text-gray-500 mt-2">A look inside our digital practice and patient journeys.</p>
            </div>
            <UBadge color="cyan" variant="soft" size="lg">Total Images: {{ galleryImages.length }}</UBadge>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square rounded-2xl overflow-hidden bg-gray-100">
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: any) => e.target.parentElement.style.display = 'none'"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-4">
                <p class="text-white text-xs font-bold uppercase tracking-wider">{{ img.source }} Photo</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-center gap-12 mb-16">
            <div class="shrink-0 text-center md:text-left">
              <p class="text-6xl font-black text-gray-900">{{ b.review_rating }}</p>
              <div class="flex items-center gap-1 my-3 justify-center md:justify-start">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-gray-500 uppercase tracking-widest text-xs font-bold">{{ b.review_count }} Selected Reviews</p>
            </div>
            <div class="h-px w-full md:h-20 md:w-px bg-gray-200"></div>
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold mb-4">What Our Patients Say</h2>
              <p class="text-gray-600">From Karachi to London, our patients value the professionalism, precision, and innovative approach of our specialist team.</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in b.reviews.slice(0, 6)" :key="review.review_id || idx" class="bg-gray-50 p-8 rounded-3xl flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-cyan-100 text-cyan-700"
                />
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex items-center gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-gray-700 leading-relaxed text-sm line-clamp-6 mb-4">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="mt-auto pt-4 border-t border-gray-200 flex justify-between items-center">
                <span class="text-xs font-bold text-cyan-600 uppercase">Verified Patient</span>
                <UIcon name="i-lucide-quote" class="size-5 text-gray-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-20 lg:py-32 bg-gray-50 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faqItems" variant="ghost" color="gray" :ui="{ wrapper: 'divide-y divide-gray-200' }">
            <template #default="{ item, open }">
              <button class="w-full flex items-center justify-between py-6 text-left focus:outline-hidden">
                <span class="text-lg font-bold text-gray-900">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-gray-400" />
              </button>
            </template>
            <template #item="{ item }">
              <p class="pb-6 text-gray-600 leading-relaxed">{{ item.content }}</p>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact & Hours -->
      <section id="contact" class="py-20 lg:py-32 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-20">
            <!-- Left: Contact Details & Form -->
            <div>
              <h2 class="text-4xl font-extrabold mb-4">Get in Touch</h2>
              <p class="text-gray-600 mb-12">Have a question or want to book an evaluation? Our team is ready to help.</p>

              <div class="space-y-8 mb-16">
                <div v-if="b.address" class="flex items-start gap-4">
                  <div class="size-10 bg-cyan-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900">Visit Us</p>
                    <p class="text-gray-600">{{ b.address }}</p>
                    <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand) hover:underline mt-2 inline-block">Get Directions</a>
                  </div>
                </div>
                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="size-10 bg-cyan-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900">Call Us</p>
                    <p class="text-gray-600">{{ b.phone }}</p>
                    <p class="text-xs text-gray-400 mt-1">Available Mon-Sat, 10 AM - 7 PM</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 bg-cyan-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900">Email Us</p>
                    <p class="text-gray-600">doxclinical@gmail.com</p>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-white border border-gray-100 p-8 rounded-3xl shadow-lg">
                <h3 class="text-xl font-bold mb-6">Send an Enquiry</h3>
                
                <div v-if="formStatus === 'success'" class="bg-green-50 border border-green-200 p-6 rounded-xl text-green-800" aria-live="polite">
                  <p class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                    Email app opened!
                  </p>
                  <p class="text-sm mt-2">Your message has been prepared in your email application. Please remember to press "Send" in your email client to complete the process.</p>
                  <UButton color="gray" variant="ghost" class="mt-4" @click="formStatus = 'idle'">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleFormSubmit" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="sr-only">
                    <label for="website">Website</label>
                    <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="name" class="block text-sm font-bold text-gray-700 mb-1">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">{{ formErrors.name }}</p>
                  </div>

                  <div>
                    <label for="email" class="block text-sm font-bold text-gray-700 mb-1">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">{{ formErrors.email }}</p>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-bold text-gray-700 mb-1">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-gray-700 mb-1">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 px-6 rounded-xl shadow-lg transition-all transform active:scale-95 disabled:opacity-70 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      {{ formStatus === 'sending' ? 'Preparing...' : 'Send Enquiry' }}
                    </button>
                    <p class="text-[10px] text-gray-400 mt-3 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>

            <!-- Right: Hours & Map -->
            <div class="mt-20 lg:mt-0">
              <!-- Opening Hours -->
              <div class="bg-gray-50 p-8 lg:p-12 rounded-3xl mb-8">
                <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  Opening Hours
                </h3>
                <ul class="space-y-4">
                  <li v-for="(hours, day) in b.open_hours" :key="day" class="flex justify-between items-center py-2 border-b border-gray-200/50 last:border-0" :class="{ 'bg-cyan-50/50 -mx-4 px-4 rounded-lg font-bold': todayDay === day }">
                    <span class="text-gray-700 flex items-center gap-2">
                      {{ day }}
                      <UBadge v-if="todayDay === day" size="xs" color="cyan" variant="solid" class="bg-(--brand) text-white">Today</UBadge>
                    </span>
                    <span class="text-gray-900">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                  </li>
                </ul>
              </div>

              <!-- Map Embed -->
              <div v-if="b.latitude && b.longitude" class="rounded-3xl overflow-hidden border border-gray-100 shadow-lg aspect-square bg-gray-100">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_ALT&q=${b.latitude},${b.longitude}`"
                  v-if="false"
                ></iframe>
                <!-- Real Fallback Embed logic -->
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  scrolling="no"
                  marginheight="0"
                  marginwidth="0"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&hl=en&z=15&amp;output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5 text-white" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-gray-400 max-w-sm leading-relaxed">
              Specialist dental practice focusing on digital dentistry, oral rehabilitation, and advanced implant solutions in Karachi, Pakistan.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-gray-400 hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="text-gray-400 hover:text-white transition-colors">Specialist Services</a></li>
              <li><a href="#reviews" class="text-gray-400 hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#contact" class="text-gray-400 hover:text-white transition-colors">Contact & Location</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6">Location</h4>
            <p class="text-gray-400 text-sm leading-loose">
              {{ b.address }}<br />
              {{ b.complete_address?.city }}, {{ b.complete_address?.country }}
            </p>
            <p class="text-gray-400 text-sm mt-4">
              {{ b.phone }}
            </p>
          </div>
        </div>
        <div class="border-t border-gray-800 pt-10 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-gray-500 text-xs">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.
          </p>
          <div class="flex gap-6 text-gray-500">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white"><UIcon name="i-lucide-map" class="size-5" /></a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-gray-200 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 shadow-2xl">
      <UButton 
        v-if="b.phone" 
        :to="`tel:${b.phone.replace(/\s+/g, '')}`" 
        size="lg" 
        block 
        color="cyan" 
        variant="solid" 
        class="bg-(--brand) text-white rounded-xl grow flex-1 h-12"
      >
        <template #leading>
          <UIcon name="i-lucide-phone" class="size-5" />
        </template>
        Call Us
      </UButton>
      <UButton 
        to="#contact" 
        size="lg" 
        block 
        color="gray" 
        variant="solid" 
        class="bg-gray-100 text-gray-900 rounded-xl grow flex-1 h-12"
      >
        <template #leading>
          <UIcon name="i-lucide-calendar" class="size-5" />
        </template>
        Book
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
:root {
  --brand: #0891b2;
  --brand-dark: #0e7490;
  --brand-soft: #ecfeff;
  --brand-ink: #164e63;
}

.bg-brand { background-color: var(--brand); }
.text-brand { color: var(--brand); }

/* Smooth section anchors */
section {
  scroll-margin-top: 5rem;
}

/* Fix for long reviews */
.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
