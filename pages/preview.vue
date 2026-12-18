<template>
    <div class="page page--default">
        <!-- Error State -->
        <div v-if="error" class="p-6 my-4 bg-red-100 text-red-800 rounded">
            <h2>⚠️ Preview Fetch Failed</h2>
            <p>Unable to load draft for ID: {{ route.query.id }}</p>
        </div>

    
        <!-- Render Content -->
        <template v-else-if="pageData">
            <div class="preview-banner">
                Preview Mode — Viewing Draft (ID: {{ pageId }})
            </div>
            <Breadcrumbs
                v-if="breadcrumbs.length && route.params?.slug != ''"
                :items="breadcrumbs"
                :current="{
                    title: title,
                    url: fullPath,
                }"
            />
            <IntroContext
                :class="[
                    heading_visible ? '' : 'sr-only--heading',
                    excerpt_visible ? '' : 'sr-only--excerpt',
                ]"
                :heading="title"
                :headingElement="'h1'"
                :subheading="excerpt"
            />
            <ArticleGrid
                v-if="pageType === 'events'"
                class="article-grid--event-meta"
                :bordered="true"
                :columns="'4'"
                :items="[
                    {
                        heading: 'Location',
                        paragraph: location ? location.charAt(0).toUpperCase() + location.slice(1) : '',
                    },
                    {
                        heading: 'Space',
                        paragraph: address ? address : '',
                    },
                    {
                        heading: 'Date',
                        paragraph: String(date),
                    },
                    {
                        heading: 'Time',
                        paragraph: start_time + '&ndash;' + end_time + (timezone ? ' (' + timezone + ')' : ''),
                    },
                ]"
            />
            <ArticleGrid
                v-if="pageType === 'exhibitions'"
                class="article-grid--event-meta"
                :bordered="true"
                :columns="'3'"
                :items="[
                    {
                        heading: 'Location',
                        paragraph: location ? location.charAt(0).toUpperCase() + location.slice(1) : '',
                    },
                    {
                        heading: 'Space',
                        paragraph: address ? address : '',
                    },
                    {
                        heading: 'Dates',
                        paragraph: end_date
                            ? `${formatDate(String(date))}&ndash;${formatDate(String(end_date))}`
                            : formatDate(String(date)),
                    },
                ]"
            />
            <BaseModule v-for="(item, index) in components" :key="index" :moduleData="item" />
        </template>
    </div>
</template>

<script setup>
    import { onMounted, ref, computed } from 'vue';
    import transitionConfig from '../helpers/transitionConfig';
    import formatDate from '~/helpers/formatDate';

    const props = defineProps({
        interface: {
            type: Object,
            default: () => ({ backend: '' }),
        },
    });

    definePageMeta({
        pageTransition: transitionConfig,
    });

    const route = useRoute();
    const fullPath = route.fullPath;

    const pageId = computed(() => route.query.id);
    const pageType = computed(() => route.query.type || 'page');

    // ✅ FIX 1: useState syncs the exact same timestamp between Server and Client
    const cacheBuster = useState(`preview-ts-${pageId.value}`, () => Date.now());

    // ✅ FIX 2: Keep the useFetch key consistent for hydration
    const { data: draftResponse, error } = await useFetch(
        () => `/api/wp-draft/${pageId.value}`,
        {
            query: { 
                type: pageType.value, 
                _t: cacheBuster.value,
            },
            key: `preview-${pageType.value}-${pageId.value}`,
            getCachedData: () => undefined, // Always fetch fresh, never reuse Nuxt client cache
        }
    );

    const pageData = computed(() => draftResponse.value || null);
    const breadcrumbs = computed(() => pageData.value?.breadcrumbs || []);

    const title = computed(() => {
        return (pageData.value?.title?.rendered || '')
            .replace(/–/g, '-')
            .replace(/“/g, '"')
            .replace(/”/g, '"')
            .replace(/’/g, "'");
    });

    const excerpt = computed(() => {
        return (pageData.value?.excerpt?.rendered || '').replace(/<\/?[^>]+(>|$)/g, '');
    });

    const heading_visible = computed(() => pageData.value?.acf?.heading_visible ?? true);
    const excerpt_visible = computed(() => pageData.value?.acf?.excerpt_visible ?? true);

    /* Event Formatting Helpers */
    const formatTime = (value) => {
        if (!value || typeof value !== 'string') return '';
        const raw = value.trim().toLowerCase();
        const match = raw.match(/^(\d{1,2}):(\d{2})(?::\d{2})?\s*(am|pm|a\.m\.|p\.m\.)?$/);
        if (!match) return value;

        let hour = Number(match[1]);
        const minutes = match[2];
        const meridiem = match[3]?.replace(/\./g, '');

        if (meridiem === 'am' || meridiem === 'pm') {
            const displayHour = hour === 0 ? 12 : hour > 12 ? hour - 12 : hour;
            return `${displayHour}:${minutes} ${meridiem === 'am' ? 'a.m.' : 'p.m.'}`;
        }

        const computedMeridiem = hour >= 12 ? 'p.m.' : 'a.m.';
        const displayHour = hour === 0 ? 12 : hour > 12 ? hour - 12 : hour;
        return `${displayHour}:${minutes} ${computedMeridiem}`;
    };

    const formatAcfDate = (value) => {
        if (!value || typeof value !== 'string' || value.length < 8) return '';
        return new Date(
            `${value.substr(0, 4)}-${value.substr(4, 2)}-${value.substr(6, 2)}T00:00:00`
        ).toLocaleDateString('en-US', {
            year: 'numeric',
            month: 'long',
            day: '2-digit',
            hour12: false,
        });
    };

    // ✅ FIX 3: Wrap event fields in computed() so they update when pageData resolves
    const location = computed(() =>
        pageType.value === 'events' || pageType.value === 'exhibitions' ? pageData.value?.acf?.location || '' : ''
    );
    const address = computed(() =>
        pageType.value === 'events' || pageType.value === 'exhibitions' ? pageData.value?.acf?.address || '' : ''
    );

    const date = computed(() => {
        if (pageType.value === 'events'){
        const start = formatAcfDate(pageData.value?.acf?.date);
        const end = formatAcfDate(pageData.value?.acf?.end_date);
        return start && end && start !== end ? `${start}&ndash;${end}` : start;
        } else if (pageType.value === 'exhibitions') {
            const postDate = pageData?.value?.acf?.date
            const date = postDate
        ? new Date(
              `${postDate.substr(0, 4)}-${postDate.substr(4, 2)}-${postDate.substr(6, 2)}T00:00:00`
          ).toLocaleDateString('en-US', {
              year: 'numeric',
              month: 'long',
              day: '2-digit',
              hour12: false,
          })
        : '';

        return date;
        }
    });
    
    // for exhibitions
    let end_date;
    if (pageData?.value?.acf?.end_date) {
        end_date = new Date(
            `${pageData.value.acf.end_date.substr(0, 4)}-${pageData.value.acf.end_date.substr(
                4,
                2
            )}-${pageData.value.acf.end_date.substr(6, 2)}T00:00:00`
        ).toLocaleDateString('en-US', {
            year: 'numeric',
            month: 'long',
            day: '2-digit',
            hour12: false,
        });
    }

    const start_time = computed(() =>
        pageData.value?.acf?.start_time ? formatTime(pageData.value.acf.start_time) : ''
    );
    const end_time = computed(() =>
        pageData.value?.acf?.end_time ? formatTime(pageData.value.acf.end_time) : ''
    );
    const timezone = computed(() => pageData.value?.acf?.timezone?.trim() || '');

    const components = computed(() => {
        const blocks = pageData.value?.block_data ?? [];
        return blocks.map((comp, i) => {
            let component = { ...comp };
            const blockName = component.blockName || '';
            component.type = blockName.replace('acf/', '').replace(/\//g, '-');

            return {
                layoutPosition: i,
                type: component.type,
                ...(component.attrs?.data || {}),
                attrs: component.attrs?.data ? undefined : component.attrs,
                innerHTML: component.rendered ? component.rendered : undefined,
            };
        });
    });

    const hasFileExtension = (fileName) => {
        return fileName ? fileName.includes('.pdf') : false;
    };

    const timeLeft = ref(1);

    onMounted(() => {
        setInterval(async () => {
            if (timeLeft.value === 1) {
                if (hasFileExtension(route.path)) {
                    navigateTo(`${props.interface.backend}${route.path}`, {
                        external: true,
                    });

                    history.pushState(null, document.title, location.href);
                    window.addEventListener('popstate', () => {
                        history.pushState(null, document.title, location.href);
                    });
                }
            }
            timeLeft.value = timeLeft.value - 1;
        }, 100);
    });
</script>

<style scoped>
.preview-banner {
    background-color: #ba0c2f; /* Exact Tailwind amber-500 hex */
    color: #fff;
    padding: 0.5rem 1rem;       /* py-2 (8px) px-4 (16px) */
    text-align: center;         /* text-center */
    font-size: 1.5rem;        /* text-sm (14px) */
    font-weight: 700;           /* font-bold */
    font-family: "Libre Franklin", sans-serif;
}
</style>