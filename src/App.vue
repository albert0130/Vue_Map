<template>
  <div class="min-h-screen flex flex-col bg-white text-slate-800 font-ui">
    <!-- Header -->
    <header class="border-b bg-white/90 backdrop-blur sticky top-0 z-40">
      <div class="w-full px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-[68px]">
          <div class="flex items-center gap-6">
            <img src="/logo.png" alt="Georgia Foreclosure" class="h-8 w-auto" />
            <nav class="hidden md:flex items-center gap-8 font-medium">
              <button class="relative" :class="{'text-sky-800': tab==='foreclosure'}" @click="tab='foreclosure'">
                Foreclosure List
                <span v-if="tab==='foreclosure'" class="absolute -bottom-2 left-0 right-0 h-0.5 bg-sky-800"></span>
              </button>
              <button :class="{'text-sky-800': tab==='custom'}" @click="tab='custom'">Custom List</button>
              <button :class="{'text-sky-800': tab==='contact'}" @click="tab='contact'">Contact</button>
            </nav>
          </div>
          <div class="flex items-center gap-4">
            <span class="hidden sm:inline text-sm text-slate-600">Professional Plan</span>
            <div class="h-9 w-9 rounded-full bg-slate-800 text-white grid place-items-center text-sm font-bold">PP</div>
          </div>
        </div>
      </div>
    </header>

    <!-- Body -->
    <main class="w-full flex-1 px-4 sm:px-6 lg:px-8 py-4">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Left: Filters + Map -->
        <section class="lg:col-span-6 space-y-3">
          <div class="flex flex-wrap items-center gap-3">
            <!-- County -->
            <div class="relative">
              <button @click="toggleDropdown('county')" class="px-5 py-2 rounded-full border flex items-center gap-2 shadow-sm bg-white">
                <span class="font-medium">County</span>
                <span class="i">▾</span>
              </button>
              <div v-if="openDropdown==='county'" v-click-outside="() => openDropdown=null" class="absolute mt-2 w-56 bg-white border rounded-lg shadow z-20 p-2">
                <label class="flex items-center gap-2 p-2 rounded hover:bg-slate-50">
                  <input type="radio" name="county" value="all" v-model="filters.county" />
                  <span>All Subscribed</span>
                </label>
                <div class="max-h-60 overflow-auto">
                  <label v-for="c in counties" :key="c" class="flex items-center gap-2 p-2 rounded hover:bg-slate-50">
                    <input type="radio" name="county" :value="c" v-model="filters.county" />
                    <span>{{ c }}</span>
                  </label>
                </div>
              </div>
            </div>

            <!-- Month -->
            <div class="relative">
              <button @click="toggleDropdown('month')" class="px-5 py-2 rounded-full border flex items-center gap-2 shadow-sm bg-white">
                <span class="font-medium">Month</span>
                <span class="i">▾</span>
              </button>
              <div v-if="openDropdown==='month'" v-click-outside="() => openDropdown=null" class="absolute mt-2 w-64 bg-white border rounded-lg shadow z-20 p-2">
                <div class="px-2 py-1 text-xs uppercase tracking-wide text-slate-500">Previous Auctions</div>
                <div class="max-h-60 overflow-auto">
                  <label v-for="m in months" :key="m.value" class="flex items-center gap-2 p-2 rounded hover:bg-slate-50">
                    <input type="radio" name="month" :value="m.value" v-model="filters.month" @change="onMonthChange" />
                    <span>{{ m.label }}</span>
                  </label>
                </div>
              </div>
            </div>

            <!-- List -->
            <div class="relative">
              <button @click="toggleDropdown('list')" class="px-5 py-2 rounded-full border flex items-center gap-2 shadow-sm bg-white">
                <span class="font-medium">List</span>
                <span class="i">▾</span>
              </button>
              <div v-if="openDropdown==='list'" v-click-outside="() => openDropdown=null" class="absolute mt-2 w-48 bg-white border rounded-lg shadow z-20 p-2">
                <div class="px-2 py-1 text-xs uppercase tracking-wide text-slate-500">List</div>
                <label class="flex items-center gap-2 p-2 rounded hover:bg-slate-50">
                  <input type="radio" name="list" value="all" v-model="filters.listType" />
                  <span>All</span>
                </label>
                <label class="flex items-center gap-2 p-2 rounded hover:bg-slate-50">
                  <input type="radio" name="list" value="favorites" v-model="filters.listType" />
                  <span>Favorites</span>
                </label>
              </div>
            </div>
          </div>

          <div id="map" class="map-container rounded-xl overflow-hidden border" />
        </section>

        <!-- Right: Results -->
        <section class="lg:col-span-6 space-y-3">
          <!-- Right panel header: two rows -->
          <div class="space-y-3">
            <!-- Row 1: Showing ... | View toggle List/Tile -->
            <div class="flex items-center justify-between">
              <div class="text-sm text-slate-600">Showing {{ filtered.length }} properties</div>
            <div class="flex items-center gap-3 text-sm">
                <span class="text-slate-500">View</span>
                <button @click="viewAsList = !viewAsList" :aria-pressed="viewAsList" class="relative inline-flex h-5 w-9 items-center rounded-full transition-colors" :class="viewAsList ? 'bg-sky-500' : 'bg-slate-300'">
                  <span class="inline-block h-4 w-4 transform rounded-full bg-white transition" :class="viewAsList ? 'translate-x-4' : 'translate-x-1'"></span>
                </button>
              <button @click="viewAsList=false" :class="['font-medium', !viewAsList ? 'link-blue' : 'text-slate-600']">List</button>
              <button @click="viewAsList=true" :class="['font-medium', viewAsList ? 'link-blue' : 'text-slate-600']">Tile</button>
              </div>
            </div>

            <!-- Row 2: filter chips + Save/Export -->
            <div class="flex items-center justify-between">
              <div class="control-row text-sm">
                <button class="panel-chip">Beds & Baths <span>▾</span></button>
                <button class="panel-chip">Value & Debt <span>▾</span></button>
                <button class="panel-chip">More <span>▾</span></button>
                <button class="panel-chip">Filter <span>▾</span></button>
              </div>
              <div class="flex items-center gap-4">
                <button class="brand-blue border-b-2 leading-none pb-[2px]" style="border-color:#2e6383">Save Search</button>
                <button class="px-4 py-2 rounded-full accent-orange-bg text-white text-sm font-medium shadow-sm">Export List</button>
              </div>
            </div>
          </div>

          <div v-if="loading" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div v-for="n in 4" :key="n" class="rounded-xl border p-3">
              <div class="h-32 rounded-md skeleton"></div>
              <div class="mt-3 h-4 w-2/3 rounded skeleton"></div>
              <div class="mt-2 h-4 w-1/2 rounded skeleton"></div>
              <div class="mt-4 grid grid-cols-4 gap-2">
                <div v-for="m in 4" :key="m" class="h-10 rounded skeleton"></div>
              </div>
            </div>
          </div>

          <div v-if="!loading && !viewAsList" class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-6">
            <article v-for="p in paged" :key="p.id" class="tile-card card bg-white rounded-md overflow-hidden">
              <div class="top-card-sec">
                <div class="img-wrapper">
                  <img :src="p.image" class="card-img-top img-fluid" alt="image" />
                </div>
                <div class="top-contents">
                  <div class="label-btn">
                    <span class="inline-block btn-sm" style="background:#ffffff;color:#2e6383;border-radius:10px;padding:4px 8px;">{{ p.county }}</span>
                  </div>
                  <div class="like-btn-wrap">
                    <button @click="toggleFavorite(p)" class="like-btn" :class="{ 'favorited': p.favorite }" :title="p.favorite ? 'Remove from favorites' : 'Add to favorites'" aria-label="favorite">
                      <i class="far fa-heart"></i>
                      <i class="fas fa-heart"></i>
                    </button>
                  </div>
                </div>
              </div>
              <div class="card-body">
                <p class="card-text address">{{ p.address }}</p>
                <div class="value-cards">
                  <div class="value-card after-repair-val dark-box flex flex-col">
                    <span>After Repair Value</span>
                    <span class="value">{{ formatMoney(p.value) }}</span>
                  </div>
                  <div class="vr-divider"></div>
                  <div class="value-card fcl-amt light-box flex flex-col">
                    <span>Foreclosure Amt</span>
                    <span class="value">$–</span>
                  </div>
                </div>
              </div>
              <div class="card-footer p-0 card-ft-info">
                <ul class="info-lists ps-0 m-0">
                  <li class="info-list"><span>Beds</span><span>{{ p.beds }}</span></li>
                  <li class="info-list"><span>Baths</span><span>{{ p.baths }}</span></li>
                  <li class="info-list"><span>Sq. Ft.</span><span>{{ p.sqft }}</span></li>
                  <li class="info-list"><span>Built</span><span>{{ p.year }}</span></li>
                </ul>
              </div>
            </article>
          </div>

          <div v-if="!loading && viewAsList" class="overflow-hidden rounded-xl border">
            <div class="grid grid-cols-12 gap-2 bg-slate-800 text-white px-3 py-2 text-sm font-semibold">
              <div class="col-span-6">Address</div>
              <div class="col-span-2 text-right">Est. Value</div>
              <div class="col-span-1 text-center">Beds</div>
              <div class="col-span-1 text-center">Bath</div>
              <div class="col-span-1 text-center">Sq Ft</div>
              <div class="col-span-1 text-center">Bld Yr</div>
            </div>
            <div v-for="p in paged" :key="p.id" class="grid grid-cols-12 gap-2 px-3 py-2 odd:bg-slate-50">
              <div class="col-span-6">
                <div class="font-semibold">{{ p.address }}</div>
                <div class="text-xs text-slate-500">{{ p.city }}, GA {{ p.zip }}</div>
              </div>
              <div class="col-span-2 text-right font-semibold">{{ formatMoney(p.value) }}</div>
              <div class="col-span-1 text-center">{{ p.beds }}</div>
              <div class="col-span-1 text-center">{{ p.baths }}</div>
              <div class="col-span-1 text-center">{{ p.sqft }}</div>
              <div class="col-span-1 text-center">{{ p.year }}</div>
            </div>
          </div>

          <div v-if="!loading" class="flex items-center justify-end gap-2 pt-2">
            <button class="px-3 py-1 rounded border" :disabled="page===1" @click="page--">Previous</button>
            <span class="px-3 py-1 rounded border bg-slate-800 text-white">{{ page }}</span>
            <button class="px-3 py-1 rounded border" :disabled="page===pageCount" @click="page++">Next</button>
          </div>
        </section>
      </div>
    </main>

    <!-- Footer -->
    <footer class="mt-8 border-t">
      <div class="w-full px-4 sm:px-6 lg:px-8 py-6 flex items-center justify-between text-sm text-slate-600">
        <div>© 2025 GeorgiaForeclosure. All rights reserved.</div>
        <div class="flex items-center gap-4">
          <a href="#" class="hover:underline">Privacy Policy</a>
          <span class="text-slate-400">|</span>
          <a href="#" class="hover:underline">Terms of Service</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref, reactive, computed, watch } from 'vue';
import L from 'leaflet';
import data from './assets/data.json';

const tab = ref('foreclosure');
const openDropdown = ref<string|null>(null);
const loading = ref(true);
const viewAsList = ref(false);
const page = ref(1);
const pageSize = 10;

type P = typeof data.properties[number];
const all = ref<P[]>([]);
const filters = reactive({ county: 'all', month: '', listType: 'all' });

const months = ref([
  { label: 'December', value: '2025-12' },
  { label: 'November', value: '2025-11' },
  { label: 'October', value: '2025-10' },
  { label: 'September', value: '2025-09' },
  { label: 'August', value: '2025-08' },
  { label: 'July', value: '2025-07' },
  { label: 'June', value: '2025-06' },
  { label: 'May', value: '2025-05' },
  { label: 'April', value: '2025-04' },
  { label: 'March', value: '2025-03' },
  { label: 'February', value: '2025-02' },
  { label: 'January', value: '2025-01' }
]);

const counties = ref<string[]>([]);

let mapInstance: L.Map | null = null;
let markers: L.Marker[] = [];

function toggleDropdown(name: string) {
  openDropdown.value = openDropdown.value === name ? null : name;
}

function onMonthChange() {
  loading.value = true;
  setTimeout(() => (loading.value = false), 500);
}

function formatMoney(v?: number) {
  if (v == null) return '$–';
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(v);
}

function toggleFavorite(p: P) {
  p.favorite = !p.favorite;
}

const filtered = computed(() => {
  let arr = all.value.slice();
  if (filters.county !== 'all') arr = arr.filter(p => p.county === filters.county);
  if (filters.month) arr = arr.filter(p => p.month === filters.month);
  if (filters.listType === 'favorites') arr = arr.filter(p => !!p.favorite);
  return arr;
});

const pageCount = computed(() => Math.max(1, Math.ceil(filtered.value.length / pageSize)));
const paged = computed(() => filtered.value.slice((page.value-1)*pageSize, (page.value-1)*pageSize + pageSize));

watch(filtered, () => { page.value = 1; drawMarkers(); });

function drawMarkers() {
  if (!mapInstance) return;
  markers.forEach(m => m.remove());
  markers = [];
  filtered.value.forEach(p => {
    const html = `<div class=\"marker-pill\">${Math.round((p.value || 0)/1000)}k</div>`;
    const icon = L.divIcon({ html, className: '', iconSize: [50,20] });
    const marker = L.marker([p.lat, p.lng], { icon }).addTo(mapInstance!);
    marker.on('click', () => openPopup(p, marker));
    markers.push(marker);
  });
  if (filtered.value.length) {
    const group = L.featureGroup(markers);
    mapInstance!.fitBounds(group.getBounds().pad(0.2));
  }
}

function openPopup(p: P, marker: L.Marker) {
  const content = `
    <div class=\"w-[260px]\">
      <img src=\"${p.image}\" class=\"h-28 w-full object-cover rounded\" />
      <div class=\"mt-2 text-xs inline-block bg-slate-100 text-slate-700 px-2 py-1 rounded-full\">${p.county}</div>
      <div class=\"mt-1 font-semibold leading-snug\">${p.address}</div>
      <div class=\"mt-2 grid grid-cols-2 gap-2\">
        <div class=\"bg-sky-800 text-white rounded p-2 text-center\">
          <div class=\"text-[10px] uppercase opacity-80\">Estimated Home Value</div>
          <div class=\"text-lg font-bold\">${formatMoney(p.value)}</div>
        </div>
        <div class=\"bg-slate-100 text-slate-700 rounded p-2 text-center\">
          <div class=\"text-[10px] uppercase opacity-80\">Mortgage Amount</div>
          <div class=\"text-lg font-bold\">$–</div>
        </div>
      </div>
      <div class=\"mt-2 grid grid-cols-4 text-center text-xs gap-2\">
        <div><div class=\"text-slate-500\">Beds</div><div class=\"font-semibold\">${p.beds}</div></div>
        <div><div class=\"text-slate-500\">Baths</div><div class=\"font-semibold\">${p.baths}</div></div>
        <div><div class=\"text-slate-500\">Sq. Ft.\</div><div class=\"font-semibold\">${p.sqft}</div></div>
        <div><div class=\"text-slate-500\">Built</div><div class=\"font-semibold\">${p.year}</div></div>
      </div>
    </div>`;
  marker.bindPopup(content).openPopup();
}

onMounted(() => {
  // load data
  all.value = data.properties as P[];
  counties.value = Array.from(new Set(all.value.map(p => p.county))).sort();
  const monthsInData = Array.from(new Set(all.value.map(p => p.month))).sort().reverse();
  filters.month = monthsInData[0] || '';
  loading.value = false;

  // init map
  mapInstance = L.map('map', { zoomControl: true });
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19, attribution: '&copy; OpenStreetMap contributors' }).addTo(mapInstance);
  mapInstance.setView([33.7490, -84.3880], 9);
  drawMarkers();
});

</script>

<script lang="ts">
export default {
  directives: {
    'click-outside': {
      beforeMount(el: HTMLElement, binding: any) {
        (el as any).__vueClickOutside__ = (event: MouseEvent) => {
          if (!(el === event.target || el.contains(event.target as Node))) {
            binding.value(event);
          }
        };
        document.addEventListener('click', (el as any).__vueClickOutside__);
      },
      unmounted(el: HTMLElement) {
        document.removeEventListener('click', (el as any).__vueClickOutside__);
        delete (el as any).__vueClickOutside__;
      }
    }
  }
};
</script>

<style scoped>
.i { line-height: 0; }
</style>


