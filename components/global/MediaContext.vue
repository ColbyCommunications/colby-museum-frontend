<template>
    <div
        class="media-context"
        :class="[
            Number(reverse) ? 'media-context--reverse' : '',
            variant ? `media-context--${variant}` : '',
            newItems.length == 1 ? 'media-context--single-slide' : '',
        ]"
        ref="mediacontext"
    >
        <div class="media-context__inner grid">
            <!-- Static Featured Element -->
            <div
                v-if="variant == 'overflow' && featuredItem"
                class="media-context__featured-static"
            >
                <div class="glide__context">
                    <Context
                        :size="'small'"
                        :heading="featuredItem.post.title.rendered"
                        :subheading="
                            formatDate(featuredItem.post.acf.date, 'events') +
                            (featuredItem.post.acf.end_date &&
                            featuredItem.post.acf.date != featuredItem.post.acf.end_date
                                ? `&ndash;${formatDate(featuredItem.post.acf.end_date, 'events')}`
                                : '')
                        "
                        :subheading2="
                            featuredItem.post.type == 'events'
                                ? `${formatTime(featuredItem.post.acf.start_time)}&ndash;${formatTime(
                                      featuredItem.post.acf.end_time,
                                  )}${featuredItem.post.acf.timezone?.trim() ? ' (' + featuredItem.post.acf.timezone.trim() + ')' : ''}`
                                : undefined
                        "
                        :button="{
                            title:
                                featuredItem.post.type == 'events'
                                    ? 'Event Details'
                                    : 'Exhibition Details',
                            url: featuredItem.post.link,
                        }"
                    />
                </div>
                <div class="media-context__image">
                    <NuxtLink
                        :to="featuredItem.post.link.replace(/^.*\/\/[^\/]+/, '').replace(/\/$/, '')"
                        :aria-label="featuredItem.post.title.rendered"
                    >
                        <PictureLoader
                            :classes="'object-cover'"
                            :post="featuredItem.post"
                            :loading="'eager'"
                        />
                    </NuxtLink>
                </div>
                <div class="glide__small-context">
                    <Context
                        :size="'small'"
                        :paragraph="featuredItem.post.post_excerpt.replace(/<\/?[^>]+(>|$)/g, '')"
                    />
                </div>
            </div>

            <!-- Carousel Component -->
            <div ref="carousel" class="media-context__media">
                <div class="media-context__media-inner">
                    <div class="horizontal-curtain" ref="curtain" />

                    <div
                        v-if="variant == 'overflow' && (newItems.length > 0 || items)"
                        class="media-context__chevrons"
                    >
                        <ChevronBtn @click="changeSlide('prev')" :title="'Previous Slide'" />
                        <ChevronBtn @click="changeSlide('next')" :title="'Next Slide'" />
                    </div>
                    <div
                        class="glide"
                        data-glide-window
                        role="group"
                        aria-roledescription="carousel"
                        aria-label="Museum image carousel"
                    >
                        <div class="glide__track" data-glide-el="track">
                            <ul class="glide__slides">
                                <li
                                    v-if="items_type == 'objects'"
                                    v-for="(item, index) in items"
                                    class="glide__slide"
                                    role="group"
                                    aria-roledescription="slide"
                                    :aria-label="`Slide ${index + 1} of ${items.length}`"
                                >
                                    <button
                                        class="media-context__image"
                                        v-if="modal"
                                        @click="toggleModal()"
                                    >
                                        <Picture
                                            v-if="item.image"
                                            :classes="'object-cover'"
                                            :alt="item.image.alt_text"
                                            :sizes="item.image.media_details.sizes"
                                            :loading="'eager'"
                                        />
                                    </button>
                                    <div class="media-context__image" v-else>
                                        <NuxtLink
                                            v-if="item.button && item.image"
                                            :to="
                                                item.button.url
                                                    .replace(/^.*\/\/[^\/]+/, '')
                                                    .replace(/\/$/, '')
                                            "
                                        >
                                            <Picture
                                                :classes="'object-cover'"
                                                :alt="item.image.alt_text"
                                                :sizes="item.image.media_details.sizes"
                                                :loading="'eager'"
                                            />
                                        </NuxtLink>
                                        <VueImageZoomer
                                            v-else-if="artificialDelayFinished && item.image"
                                            :regular="
                                                item.image.media_details.sizes.full.source_url
                                            "
                                            :click-zoom="true"
                                            :lazyload="index == 0 ? false : true"
                                        />
                                        <div
                                            v-if="
                                                item.image &&
                                                item.image.caption &&
                                                variant == 'full-width'
                                            "
                                            class="media-context__caption"
                                            v-html="
                                                item.image.caption.rendered.replace(
                                                    /<\/?[^>]+(>|$)/g,
                                                    '',
                                                )
                                            "
                                        />
                                    </div>
                                </li>
                                <li
                                    v-else-if="newItems.length > 0"
                                    v-for="(item, index) in newItems"
                                    class="glide__slide"
                                    role="group"
                                    aria-roledescription="slide"
                                    :aria-label="`Slide ${index + 1} of ${newItems.length}`"
                                >
                                    <div v-if="variant == 'overflow'" class="glide__context">
                                        <Context
                                            v-if="item.post && item.post.post_type == 'post'"
                                            :size="'small'"
                                            :heading="item.post.post_title"
                                            :subheading="formatDate(item.post.post_date)"
                                            :button="{
                                                title: 'Read News',
                                                url: item.post.link,
                                            }"
                                        />
                                        <Context
                                            v-else-if="
                                                item.post &&
                                                (item.post.type == 'events' ||
                                                    item.post.type == 'exhibitions')
                                            "
                                            :size="'small'"
                                            :heading="item.post.title.rendered"
                                            :subheading="
                                                formatDate(item.post.acf.date, 'events') +
                                                (item.post.acf.end_date &&
                                                item.post.acf.date != item.post.acf.end_date
                                                    ? `&ndash;${formatDate(
                                                          item.post.acf.end_date,
                                                          'events',
                                                      )}`
                                                    : '')
                                            "
                                            :subheading2="
                                                item.post.post_type == 'events'
                                                    ? `${formatTime(
                                                          item.post.acf.start_time,
                                                      )}&ndash;${formatTime(
                                                          item.post.acf.end_time,
                                                      )}${item.post.acf.timezone?.trim() ? ' (' + item.post.acf.timezone.trim() + ')' : ''}`
                                                    : undefined
                                            "
                                            :button="{
                                                title:
                                                    item.post.post_type == 'events'
                                                        ? 'Event Details'
                                                        : 'Exhibition Details',
                                                url: item.post.link,
                                            }"
                                        />
                                        <Context
                                            v-else-if="item.post"
                                            :size="'small'"
                                            :subheading="formatDate(item.post.post_date)"
                                            :heading="item.post.post_title"
                                            :button="{
                                                title: 'Read News',
                                                url: item.post.link,
                                            }"
                                        />
                                        <Context
                                            v-else-if="items_type === 'collections'"
                                            :size="'embark'"
                                            :heading="item.heading"
                                            :subheading="item.subheading"
                                            :subheading2="item.subheading2"
                                            :button="item.button"
                                        />
                                        <Context
                                            v-else
                                            :size="'small'"
                                            :heading="item.heading"
                                            :subheading="item.subheading"
                                            :button="item.button"
                                        />
                                    </div>
                                    <div
                                        v-if="item.post"
                                        class="media-context__image"
                                        :class="{
                                            'media-context__image--true-aspect':
                                                variant === 'offset' && item.true_aspect_ratio,
                                        }"
                                    >
                                        <NuxtLink
                                            :to="
                                                item.post.link
                                                    .replace(/^.*\/\/[^\/]+/, '')
                                                    .replace(/\/$/, '')
                                            "
                                            :aria-label="
                                                'title' in item.post
                                                    ? item.post.title.rendered
                                                    : item.post.post_title
                                            "
                                        >
                                            <PictureLoader
                                                :classes="'object-cover'"
                                                :post="item.post"
                                                :loading="index > 0 ? 'lazy' : 'eager'"
                                            />
                                        </NuxtLink>
                                        <div
                                            v-if="
                                                !item.post &&
                                                item.image &&
                                                item.image.caption &&
                                                item.image.caption.rendered &&
                                                variant == 'full-width'
                                            "
                                            class="media-context__caption"
                                            v-html="
                                                item.image.caption.rendered.replace(
                                                    /<\/?[^>]+(>|$)/g,
                                                    '',
                                                )
                                            "
                                        />
                                    </div>
                                    <div
                                        v-else
                                        class="media-context__image"
                                        :class="{
                                            'media-context__image--true-aspect':
                                                variant === 'offset' && item.true_aspect_ratio,
                                        }"
                                    >
                                        <NuxtLink
                                            v-if="item.button && item.image"
                                            :to="
                                                item.button.url
                                                    .replace(/^.*\/\/[^\/]+/, '')
                                                    .replace(/\/$/, '')
                                            "
                                        >
                                            <!-- Video Rendering -->
                                            <video
                                                v-if="item.image.mime_type?.startsWith('video/')"
                                                :src="item.image.source_url"
                                                autoplay
                                                loop
                                                muted
                                                playsinline
                                                preload="metadata"
                                                class="media-context__video"
                                            />
                                            <!-- Image/GIF Rendering -->
                                            <Picture
                                                v-else
                                                :classes="'object-cover'"
                                                :alt="item.image.alt_text || 'Media'"
                                                :sizes="item.image.media_details.sizes"
                                                :loading="index > 0 ? 'lazy' : 'eager'"
                                            />
                                        </NuxtLink>

                                        <template v-else-if="item.image">
                                            <!-- Video Rendering -->
                                            <video
                                                v-if="item.image.mime_type?.startsWith('video/')"
                                                :src="item.image.source_url"
                                                autoplay
                                                loop
                                                muted
                                                playsinline
                                                preload="metadata"
                                                class="media-context__video"
                                            />
                                            <!-- Image/GIF Rendering -->
                                            <Picture
                                                v-else
                                                :classes="'object-cover'"
                                                :alt="item.image.alt_text || 'Media'"
                                                :sizes="item.image.media_details.sizes"
                                                :loading="index > 0 ? 'lazy' : 'eager'"
                                            />
                                        </template>

                                        <div
                                            v-if="
                                                item.image &&
                                                item.image.caption &&
                                                item.image.caption.rendered &&
                                                variant == 'full-width'
                                            "
                                            class="media-context__caption"
                                            :class="{
                                                'media-context__caption--active':
                                                    activeSlide == index,
                                            }"
                                            v-html="item.image.caption.rendered"
                                        />
                                    </div>
                                    <div v-if="variant == 'overflow'" class="glide__small-context">
                                        <Context
                                            v-if="item.post && item.post.post_type == 'post'"
                                            :size="'small'"
                                            :paragraph="
                                                item.post.post_excerpt.replace(
                                                    /<\/?[^>]+(>|$)/g,
                                                    '',
                                                )
                                            "
                                        />
                                        <Context
                                            v-else-if="
                                                item.post &&
                                                (item.post.type == 'events' ||
                                                    item.post.type == 'exhibitions')
                                            "
                                            :size="'small'"
                                            :paragraph="
                                                item.post.post_excerpt.replace(
                                                    /<\/?[^>]+(>|$)/g,
                                                    '',
                                                )
                                            "
                                        />
                                        <Context
                                            v-else-if="item.post"
                                            :size="'small'"
                                            :paragraph="
                                                item.post.post_excerpt.replace(
                                                    /<\/?[^>]+(>|$)/g,
                                                    '',
                                                )
                                            "
                                        />
                                        <Context
                                            v-else
                                            :size="'small'"
                                            :paragraph="
                                                item.show_descriptions &&
                                                item.image &&
                                                item.image.caption
                                                    ? item.image.caption.rendered.replace(
                                                          /<\/?[^>]+(>|$)/g,
                                                          '',
                                                      )
                                                    : undefined
                                            "
                                        />
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>
                    <div
                        class="media-context__controls"
                        v-if="variant != 'offset' && variant != 'overflow' && newItems.length > 1"
                    >
                        <div v-if="newItems.length > 1" class="media-context__bullets">
                            <button
                                v-for="(item, index) in newItems"
                                class="media-context__bullet"
                                :class="{ 'media-context__bullet--active': activeSlide == index }"
                                v-text="`Navigate to slide ${index}`"
                                @click="changeSlide(index)"
                            />
                        </div>
                        <div
                            class="media-context__autoplay checkbox"
                            :class="{ 'checkbox--active': !stopped }"
                        >
                            <div class="checkbox__main">
                                <input
                                    :id="`autoplay-btn--${id}`"
                                    type="checkbox"
                                    name="autoplay"
                                    value="true"
                                    @click="toggleAutoplay()"
                                />
                            </div>
                            <label :for="`autoplay-btn--${id}`">Autoplay</label>
                        </div>
                    </div>
                    <div
                        v-if="items_type == 'objects' && variant == 'offset'"
                        class="media-context__label paragraph-style-2"
                    >
                        <IconZoomMagnifyingGlass /><strong>Click Image to Zoom</strong>
                    </div>
                </div>
            </div>
            <div
                v-if="variant != 'full-width' && variant != 'offset' && variant != 'overflow'"
                class="media-context__context"
            >
                <div
                    v-for="(item, index) in newItems"
                    class="media-context__context-panel"
                    :class="{ 'media-context__context-panel--active': activeSlide == index }"
                >
                    <Context
                        v-if="item.post && item.post.post_type == 'post'"
                        :size="'small'"
                        :heading="item.post.post_title"
                        :subheading="formatDate(item.post.post_date)"
                        :paragraph="item.post.post_excerpt.replace(/<\/?[^>]+(>|$)/g, '')"
                        :button="{
                            title: 'Read News',
                            url: item.post.link,
                        }"
                    />
                    <Context
                        v-else-if="
                            item.post &&
                            (item.post.post_type == 'events' ||
                                item.post.post_type == 'exhibitions')
                        "
                        :size="'small'"
                        :heading="item.post.post_title"
                        :subheading="
                            formatDate(item.post.acf.date, 'events') +
                            (item.post.acf.end_date && item.post.acf.date != item.post.acf.end_date
                                ? `-${formatDate(item.post.acf.end_date, 'events')}`
                                : '')
                        "
                        :paragraph="item.post.post_excerpt.replace(/<\/?[^>]+(>|$)/g, '')"
                        :button="{
                            title:
                                item.post.post_type == 'events'
                                    ? 'Event Details'
                                    : 'Exhibition Details',
                            url: item.post.link,
                        }"
                    />
                    <Context
                        v-else-if="item.post"
                        :size="'small'"
                        :subheading="formatDate(item.post.post_date)"
                        :heading="item.post.post_title"
                        :paragraph="item.post.post_excerpt.replace(/<\/?[^>]+(>|$)/g, '')"
                        :button="{
                            title: 'Read News',
                            url: item.post.link,
                        }"
                    />
                    <Context
                        v-else
                        :size="'small'"
                        :heading="item.heading"
                        :subheading="item.subheading"
                        :paragraph="item.paragraph"
                        :button="item.button"
                    />
                </div>
            </div>
            <div v-if="variant == 'offset'" class="media-context__context">
                <BigArrowBtn v-if="button" v-bind="button" />
                <div class="media-context__chevrons">
                    <ChevronBtn
                        v-if="newItems.length > 1 || items.length > 1"
                        @click="changeSlide('prev')"
                        :title="'Previous Slide'"
                    />
                    <ChevronBtn
                        v-if="newItems.length > 1 || items.length > 1"
                        @click="changeSlide('next')"
                        :title="'Next Slide'"
                    />
                </div>
                <!-- 
                  FIX: Added safety checks below to gracefully skip captions 
                  if `item.image` or `item.image.caption` is null/undefined 
                -->
                <div class="media-context__mini-captions">
                    <div class="vertical-curtain" ref="pcurtain" />
                    <div v-if="typeof items != 'number'" v-for="(item, index) in items">
                        <p
                            class="media-context__context-panel"
                            :class="{
                                'media-context__context-panel--active': activeSlide == index,
                            }"
                        >
                            <span
                                v-if="item.image && item.image.caption"
                                v-html="item.image.caption.rendered"
                            />
                        </p>
                    </div>
                    <div v-else v-for="(item, index) in newItems">
                        <CaptionLoader
                            v-if="item.post"
                            class="media-context__context-panel"
                            :class="{
                                'media-context__context-panel--active': activeSlide == index,
                            }"
                            :post="item.post"
                        />
                        <p
                            v-else
                            class="media-context__context-panel"
                            :class="{
                                'media-context__context-panel--active': activeSlide == index,
                            }"
                        >
                            <span
                                v-if="item.image && item.image.caption"
                                v-html="item.image.caption.rendered"
                            />
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
    import Glide from '@glidejs/glide';
    import gsap from 'gsap';
    import axios from 'axios';
    import { useInterfaceStore } from '~/store/interface';
    import { VueImageZoomer } from 'vue-image-zoomer';
    import fetchWith from '~/helpers/fetchWith';
    import formatDate from '~/helpers/formatDate';
    import getImage from '~/helpers/getImage';
    import { useId } from 'vue';

    const getPosts = async (
        { items_type, showChronology, showVariant },
        endpoint,
        endpointCustom,
    ) => {
        let pageParams = {};

        if (items_type === 'exhibitions' || items_type === 'events') {
            endpoint = endpointCustom;

            if (items_type === 'exhibitions') {
                if (showChronology === 'past') {
                    pageParams = {
                        chronology: 'past',
                        orderby: 'end_date',
                        order: 'DESC',
                        limit: 8,
                        page: 1,
                    };
                } else if (showChronology === 'future') {
                    pageParams = {
                        orderby: 'date',
                        order: 'ASC',
                        chronology: 'future',
                        page: 1,
                        limit: 8,
                    };
                } else if (showChronology === 'current') {
                    pageParams = {
                        orderby: 'date',
                        order: 'DESC',
                        chronology: 'current',
                        page: 1,
                        limit: 8,
                    };
                }
            } else if (items_type === 'events') {
                if (showChronology === 'past') {
                    pageParams = {
                        chronology: 'past',
                        orderby: 'end_date',
                        order: 'DESC',
                        limit: 8,
                        page: 1,
                    };
                } else if (showChronology === 'future') {
                    pageParams = {
                        orderby: 'date',
                        order: 'ASC',
                        chronology: 'future',
                        page: 1,
                        limit: 8,
                    };
                } else if (showChronology === 'current') {
                    pageParams = {
                        orderby: 'date',
                        order: 'ASC',
                        chronology: 'current',
                        page: 1,
                        limit: 8,
                    };
                }
            }

            if (showVariant === 'traveling') {
                pageParams.variant = '14';
            }
        }

        const pageReqUrl = new URL(items_type, endpoint);

        const data = await $fetch.raw(pageReqUrl.href, {
            params: pageParams,
            headers: {
                'User-Agent':
                    'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
            },
        });

        let newItems = data._data.map((i) => ({
            post: i,
            event_date: i.acf && i.acf.date ? formatDate(i.acf.date, 'events-raw') : undefined,
            end_date:
                i.acf && i.acf.end_date ? formatDate(i.acf.end_date, 'events-raw') : undefined,
        }));
        return newItems;
    };

    // Updated preview-aware getPost helper
    const getPost = async (i, endpoint, type = 'post', isPreview = false) => {
        if (!i) return null;

        if (isPreview) {
            try {
                const post = await $fetch(`/api/wp-draft/${i}`, {
                    query: { type },
                });
                return Array.isArray(post) ? post.at(0) : post;
            } catch (err) {
                console.error('Failed to fetch draft post via proxy:', err);
            }
        }

        try {
            const posts = await $fetch(`${endpoint}eoe/${i}?type=${type}`);
            return Array.isArray(posts) ? posts.at(0) : posts;
        } catch (e) {
            // Fallback: If public endpoint fails or post is a draft, query via server proxy
            try {
                const post = await $fetch(`/api/wp-draft/${i}`, {
                    query: { type },
                });
                return Array.isArray(post) ? post.at(0) : post;
            } catch (err) {
                console.error('Failed to fetch singular post:', err);
                return null;
            }
        }
    };

    // Helper for safe media fetching
    const fetchImageSafely = async (rawImage, endpoint, isPreview = false) => {
        if (!rawImage) return null;

        // Helper to strip out auto-embedded videos, iframes, and unwanted markup from WP drafts
        const cleanCaption = (htmlString) => {
            if (!htmlString) return '';
            return htmlString
                .replace(/<figure[^>]*>|<\/figure>/gi, '') // Strips wrapper tags that cause margin overflow
                .replace(/<img[^>]*>/gi, '')
                .replace(/<p[^>]*>|<\/p>/gi, '')
                .replace(/\r?\n|\r/gi, '')
                .replace(/<a[^>]*>|<\/a>/gi, '')
                .replace(/<video[^>]*>[\s\S]*?<\/video>/gi, '')
                .replace(/<iframe[^>]*>[\s\S]*?<\/iframe>/gi, '')
                .replace(/\[(?:video|embed)[^\]]*\]/gi, '');
        };

        if (isPreview) {
            try {
                const imageObj = await $fetch(`/api/wp-draft/${rawImage}`, {
                    query: { type: 'media' },
                });
                const mediaDetails = imageObj.media_details || {};
                let imageAspect;
                if (mediaDetails.height > 0 && mediaDetails.width > 0) {
                    imageAspect = mediaDetails.height / mediaDetails.width;
                }
                return {
                    artist_name: imageObj.acf?.artist_name,
                    object_title: imageObj.acf?.object_title,
                    object_creation_date: imageObj.acf?.object_creation_date,
                    alt_text: imageObj.alt_text,
                    mime_type: imageObj.mime_type, // Required for template v-if
                    source_url: imageObj.source_url || imageObj.guid?.rendered, // Required for video src
                    caption: {
                        rendered: cleanCaption(
                            imageObj.description?.rendered || imageObj.caption?.rendered,
                        ),
                    },
                    media_details: {
                        sizes: {
                            full: { source_url: imageObj.source_url || imageObj.guid?.rendered },
                            desktop: {
                                aspect_ratio: imageAspect,
                                source_url: imageObj.source_url || imageObj.guid?.rendered,
                            },
                            mobile: {
                                aspect_ratio: imageAspect,
                                source_url: imageObj.source_url || imageObj.guid?.rendered,
                            },
                        },
                    },
                };
            } catch (e) {
                // Ignore and try standard helper
            }
        }

        try {
            return await getImage(rawImage, endpoint);
        } catch (e) {
            try {
                const imageObj = await $fetch(`/api/wp-draft/${rawImage}`, {
                    query: { type: 'media' },
                });
                return {
                    alt_text: imageObj.alt_text,
                    caption: {
                        rendered: cleanCaption(
                            imageObj.caption?.rendered || imageObj.description?.rendered,
                        ),
                    },
                    media_details: imageObj.media_details || { sizes: {} },
                };
            } catch (err) {
                return null;
            }
        }
    };

    const getCollection = async (i) => {
        const query = {
            sort: {
                accession_num_year: 'desc',
            },
            query: {
                bool: {
                    must: {
                        term: {
                            'Portfolios.Portfolio_ID': `${i}`,
                        },
                    },
                },
            },
        };

        const username = 'Fr2fpegcBZ';
        const password = 'Vi7vGnL3h2rtW5SuECoKRwTf';

        const data = await fetchWith(
            `https://ccma-search-proof-8365887253.us-east-1.bonsaisearch.net/stage/_search`,
            query,
            username,
            password,
        );

        const concatedObjs = (data.hits.hits ?? []).slice(0, 7);

        return await Promise.all(
            concatedObjs.map(async (item) => {
                return await getObject(item._id.replace('object/', ''));
            }),
        );
    };

    const getObject = async (i) => {
        const { data } = await axios.get(
            `https://ccma-search-proof-8365887253.us-east-1.bonsaisearch.net/future/_source/object%2F${i}`,
            {
                auth: {
                    username: 'Fr2fpegcBZ',
                    password: 'Vi7vGnL3h2rtW5SuECoKRwTf',
                },
            },
        );

        const img = data.Images.length > 0 ? data.Images[0] : undefined;
        const imgUrl = img
            ? `https://ccma-iiif-cache-service.fly.dev/iiif/2/${img.IIIF_URL.substring(
                  img.IIIF_URL.lastIndexOf('/') + 1,
              ).replace(/\.[^/.]+$/, '')}/full/${encodeURIComponent('400,')}/0/default.jpg`
            : '';

        const obj = {
            heading: data.Disp_Maker_1,
            subheading: data.Disp_Title,
            subheading2: data.Disp_Create_DT,
            button: {
                title: 'Learn More',
                url: `/objects/${data.embark_ID}`,
                srOnly: true,
            },
            image: img
                ? {
                      caption: {
                          rendered: data.Disp_Medium,
                      },
                      alt_text: data.Disp_Medium,
                      media_details: {
                          sizes: {
                              full: {
                                  source_url: imgUrl,
                              },
                              mobile: {
                                  source_url: imgUrl,
                              },
                          },
                      },
                  }
                : {
                      caption: {
                          rendered: 'No Image Available',
                      },
                      alt_text: 'No Image Available',
                      media_details: {
                          sizes: {
                              full: {
                                  source_url: `/blanks/blank_${Math.floor(
                                      Math.random() * (3 - 1 + 1) + 1,
                                  )}.png`,
                              },
                              mobile: {
                                  source_url: `/blanks/blank_${Math.floor(
                                      Math.random() * (3 - 1 + 1) + 1,
                                  )}.png`,
                              },
                          },
                      },
                  },
        };

        return obj;
    };

    const openNewTab = (blockData, i) => {
        if (
            blockData[`items_${i}_entry_type`] == 'selection' &&
            blockData[`items_${i}_open_new_tab`]
        ) {
            return blockData[`items_${i}_open_new_tab`] == 1;
        }

        return false;
    };

    export default {
        components: {
            VueImageZoomer,
        },
        props: {
            modal: {
                type: Boolean,
                required: false,
                default: false,
            },
            variant: {
                type: String,
                required: false,
            },
            reverse: {
                required: false,
            },
            button: {
                required: false,
            },
            items_type: {
                required: false,
                default: 'manual',
            },
            showChronology: {
                required: false,
            },
            showVariant: {
                required: false,
            },
            collection: {
                required: false,
            },
            items: {
                required: false,
            },
            blockData: {
                type: Object,
                required: false,
            },
            featured_event: {
                type: [Object, Number, String],
                required: false,
            },
            featured_exhibition: {
                type: [Object, Number, String],
                required: false,
            },
        },
        watch: {
            newItems: {
                deep: true,
                async handler() {
                    this.renderGlide();
                },
            },
        },
        async setup(props) {
            const route = useRoute();
            const iface = useInterfaceStore();
            const uniqueId = useId();

            const isPreview = route.path.startsWith('/preview') || !!route.query.id;

            const { data: items } = await useAsyncData(
                `mc-${props.items_type}-${props.collection ?? props.items ?? 'component'}-${props.showChronology}-${uniqueId}`,
                async () => {
                    try {
                        let featuredPostData = null;

                        if (props.variant === 'overflow') {
                            if (props.items_type === 'events' && props.featured_event) {
                                featuredPostData =
                                    typeof props.featured_event === 'object'
                                        ? props.featured_event
                                        : await getPost(
                                              props.featured_event,
                                              iface.endpoint,
                                              'events',
                                              isPreview,
                                          );
                            } else if (
                                props.items_type === 'exhibitions' &&
                                props.featured_exhibition
                            ) {
                                featuredPostData =
                                    typeof props.featured_exhibition === 'object'
                                        ? props.featured_exhibition
                                        : await getPost(
                                              props.featured_exhibition,
                                              iface.endpoint,
                                              'exhibitions',
                                              isPreview,
                                          );
                            }
                        }

                        if (
                            props.items_type !== 'manual' &&
                            props.items_type !== 'objects' &&
                            props.items_type !== 'collection'
                        ) {
                            let fetchedItems = await getPosts(
                                props,
                                iface.endpoint,
                                iface.endpointcustom,
                            );

                            let finalFeaturedItem = null;

                            if (featuredPostData) {
                                const normalizedPost = {
                                    ...featuredPostData,
                                    id: featuredPostData.ID || featuredPostData.id,
                                    title: featuredPostData.title || {
                                        rendered: featuredPostData.post_title,
                                    },
                                    post_excerpt: featuredPostData.post_excerpt || '',
                                    type: featuredPostData.post_type || featuredPostData.type,
                                    acf: featuredPostData.acf || {},
                                };

                                const featuredId = normalizedPost.id;

                                fetchedItems = fetchedItems.filter((item) => {
                                    const itemId = item.post ? item.post.ID || item.post.id : null;
                                    return itemId !== featuredId;
                                });

                                finalFeaturedItem = {
                                    post: normalizedPost,
                                    event_date: normalizedPost.acf?.date
                                        ? formatDate(normalizedPost.acf.date, 'events-raw')
                                        : undefined,
                                    end_date: normalizedPost.acf?.end_date
                                        ? formatDate(normalizedPost.acf.end_date, 'events-raw')
                                        : undefined,
                                };
                            }

                            return { fetchedItems, featuredItem: finalFeaturedItem };
                        } else if (props.items_type === 'collection') {
                            const collectionItems = await getCollection(post.acf.embark_id);
                            const post = await getPost(
                                props.collection,
                                iface.endpoint,
                                'post',
                                isPreview,
                            );

                            return { fetchedItems: collectionItems, featuredItem: null };
                        } else if (typeof props.items === 'number') {
                            const showDescriptions = Boolean(
                                props.blockData?.show_descriptions == 1 ||
                                props.blockData?.show_descriptions === true,
                            );

                            const these = await Promise.all(
                                [...Array(props.items)].map(async (el, i) => {
                                    const entryType = props.blockData[`items_${i}_entry_type`];

                                    if (entryType === 'selection') {
                                        const selection =
                                            props.blockData[`items_${i}_posts_selection`];
                                        return {
                                            post: await getPost(
                                                selection,
                                                iface.endpoint,
                                                'post',
                                                isPreview,
                                            ),
                                            heading: undefined,
                                            subheading: undefined,
                                            subheadgin2: undefined,
                                            paragraph: undefined,
                                            button: undefined,
                                            image: undefined,
                                            show_descriptions: showDescriptions,
                                            true_aspect_ratio: Boolean(
                                                props.blockData[`items_${i}_true_aspect_ratio`] ==
                                                    1 ||
                                                props.blockData[`items_${i}_true_aspect_ratio`] ===
                                                    true,
                                            ),
                                            openNewTab: openNewTab(props.blockData, i),
                                        };
                                    }

                                    const rawImage =
                                        props.blockData[`items_${i}_file`] ||
                                        props.blockData[`items_${i}_image`];
                                    const processedImage = rawImage
                                        ? await fetchImageSafely(
                                              rawImage,
                                              iface.endpoint,
                                              isPreview,
                                          )
                                        : null;
                                    console.log('Processed Image:', processedImage);

                                    return {
                                        post: undefined,
                                        heading: props.blockData[`items_${i}_heading`],
                                        subheading: props.blockData[`items_${i}_subheading`],
                                        subheading2: props.blockData[`items_${i}_subheading2`],
                                        paragraph: props.blockData[`items_${i}_paragraph`],
                                        button: props.blockData[`items_${i}_button`],
                                        image: processedImage,
                                        show_descriptions: showDescriptions,
                                        true_aspect_ratio: Boolean(
                                            props.blockData[`items_${i}_true_aspect_ratio`] == 1 ||
                                            props.blockData[`items_${i}_true_aspect_ratio`] ===
                                                true,
                                        ),
                                        openNewTab: openNewTab(props.blockData, i),
                                    };
                                }),
                            );

                            return { fetchedItems: these, featuredItem: null };
                        }
                    } catch (error) {
                        console.error('Data fetching error inside useAsyncData:', error);
                        return { fetchedItems: [], featuredItem: null };
                    }
                },
            );

            return {
                id: `${props.items_type}-${props.items}`,
                interface: iface,
                items_type: props.items_type,
                newItems: items.value?.fetchedItems ? items.value.fetchedItems : [],
                featuredItem: items.value?.featuredItem ? items.value.featuredItem : null,
                activeSlide: ref(0),
                window: undefined,
                glide: undefined,
                autoplay: ref(false),
                perView: 1,
                stopped: ref(true),
                gap: 0,
                artificialDelayFinished: true,
                loaded: false,
                renderTimeout: undefined,
            };
        },
        mounted() {
            this.renderGlide();
            if (this.items_type == 'objects') {
                this.resizeZooms();
            }
        },
        unmounted() {
            clearInterval(this.zoomInterval);
            this.zoomInterval = null;
        },
        methods: {
            renderGlide() {
                this.animate();

                if (!this.$refs.carousel) return;

                this.window = this.$refs.carousel.querySelector('[data-glide-window]');

                let breakpoints = null;

                if (this.variant == 'full-width') {
                    this.autoplay = 4000;
                    this.stopped = false;
                }

                if (this.variant == 'overflow') {
                    this.perView = 3;
                    this.gap = 40;

                    breakpoints = {
                        1000: {
                            perView: 2,
                        },
                        600: {
                            perView: 1,
                        },
                    };
                }

                if (this.window) {
                    const slideElements = this.window.querySelectorAll('.glide__slide');
                    if (slideElements.length === 0) return;

                    this.glide = new Glide(this.window, {
                        type: 'slider',
                        gap: this.gap,
                        animationDuration: 600,
                        swipeThreshold: this.items_type == 'objects' ? false : 80,
                        autoplay: this.autoplay,
                        perView: this.perView,
                        breakpoints: breakpoints,
                    }).mount();

                    this.glide.on('run', () => {
                        this.activeSlide = this.glide.index;
                    });
                }
            },
            changeSlide(s) {
                if (s == 'next') {
                    s = '>';
                } else if (s == 'prev') {
                    s = '<';
                } else {
                    s = `=${s}`;
                }

                this.glide.go(s);
            },
            pauseCarousel() {
                if (this.glide) {
                    this.glide.pause();
                }
            },
            playCarousel() {
                if (this.glide) {
                    this.glide.play();
                }
            },
            toggleAutoplay() {
                if (this.stopped) {
                    this.playCarousel();
                    this.stopped = false;
                } else {
                    this.pauseCarousel();
                    this.stopped = true;
                }
            },
            formatDate,
            formatTime(t) {
                const time = t.split(':');
                const hour = parseInt(time[0]);
                const min = time[1];
                const sec = parseInt(time[2]);
                const ampm = hour >= 12 ? ' p.m.' : ' a.m.';

                return `${hour == 12 || hour == 0 ? 12 : hour % 12}:${min
                    .replace(/\s/g, '')
                    .replace('am', ' a.m.')
                    .replace('pm', ' p.m.')}`;
            },
            animate() {
                let mm = gsap.matchMedia();

                setTimeout(
                    () => {
                        let pcurtain = this.$refs.pcurtain;

                        mm.add('(prefers-reduced-motion: no-preference)', () => {
                            gsap.to(this.$refs.curtain, {
                                width: 0,
                                duration: 0.2,
                                ease: 'expo.out',
                            });
                        });

                        mm.add('(prefers-reduced-motion: reduce)', () => {
                            gsap.to(this.$refs.curtain, {
                                width: 0,
                                duration: 0,
                                ease: 'expo.out',
                            });
                        });

                        if (pcurtain) {
                            gsap.fromTo(
                                pcurtain,
                                {
                                    top: 0,
                                    bottom: 'auto',
                                },
                                {
                                    height: 0,
                                    duration: 0.3,
                                    ease: 'expo.out',
                                },
                            );
                        }
                    },
                    this.variant == 'overflow' ? 50 : 50,
                );
            },
            toggleModal() {
                this.interface.toggleModal();
            },
            resizeZooms() {
                this.zoomInterval = setInterval(() => {
                    const container = this.$refs.carousel.querySelector('.media-context__image');
                    const vhs = this.$refs.carousel.getElementsByClassName('vh--outer');

                    Array.from(vhs).forEach((vh) => {
                        if (
                            vh.querySelector('img').width >= container.getBoundingClientRect().width
                        ) {
                            vh.querySelector('img').style.width = '100%';
                            vh.querySelector('img').style.height = 'auto';

                            Object.assign(vh.style, {
                                width: `100%`,
                                height: `${
                                    vh.querySelector('img').getBoundingClientRect().height
                                }px`,
                            });
                        } else {
                            vh.querySelector('img').style.width = 'auto';
                            vh.querySelector('img').style.height = '100%';

                            Object.assign(vh.style, {
                                width: `${vh.querySelector('img').width}px`,
                                height: '100%',
                            });
                        }
                    });

                    this.loaded = true;
                }, 1000);
            },
        },
    };
</script>

<style lang="scss">
    @use 'sass:map';
    // @import "node_modules/@glidejs/glide/src/assets/sass/glide.core";

    .media-context__featured-static {
        grid-column: span 12 / span 12;
        display: grid;
        grid-template-columns: 1fr;
        gap: 24px;
        margin-bottom: 40px;
        border-bottom: 1px solid map.get($layout-colors, ambiant);

        /* Matches the exact mobile padding used by the glide track */
        padding: 0 calc(map.get($grid-column-gutter, large) / 2);
        padding-bottom: 40px;

        .dark-mode & {
            border-bottom: 1px solid map.get($layout-dm-colors, ambiant);
        }

        @include breakpoint(medium) {
            grid-column: 2 / span 10;
            grid-template-columns: 4fr 6fr;
            column-gap: 3vw;
            margin-bottom: 6vh;

            /* Reset horizontal padding on desktop since the grid-column offset handles the inset organically */
            padding: 0;
            padding-bottom: 6vh;
        }

        .glide__context {
            @include breakpoint(medium) {
                grid-column: 1;
                grid-row: 1;
                align-self: end;
                margin-bottom: 0;
            }
        }

        .media-context__image {
            width: 100%;
            padding-bottom: 70%;

            @include breakpoint(medium) {
                grid-column: 2;
                grid-row: 1 / span 2;
                padding-bottom: 60%;
            }

            img {
                position: absolute;
                top: 0;
                left: 0;
            }

            video.media-context__video {
                position: absolute;
                inset: 0;
                width: 100%;
                height: 100%;
                display: block;
                object-fit: cover;
                object-position: center;
            }
        }

        .glide__small-context {
            @include breakpoint(medium) {
                grid-column: 1;
                grid-row: 2;
                align-self: start;
                margin-top: 2vh;
            }
        }
    }

    .media-context {
        overflow-x: clip; // Contains horizontal bleed from the slider track and wrappers

        &--inactive {
            display: none;
        }

        &--overflow {
            overflow: hidden;
        }

        &__inner {
            .media-context--overflow & {
                padding: 0;
            }
        }

        &__media,
        &__context {
            grid-column: span 12 / span 12;

            .media-context--overflow & {
                grid-column: span 11 / span 11;
            }

            @include breakpoint(medium) {
                grid-column: span 6 / span 6;

                .media-context--full-width & {
                    grid-column: span 12 / span 12;
                }
            }
        }

        &__media + &__context {
            margin-top: 32px;

            @include breakpoint(medium) {
                margin-top: 0;
            }
        }

        &__media {
            position: relative;

            .media-context--full-width & {
                overflow: hidden;
            }

            @include breakpoint(medium) {
                .media-context--offset & {
                    grid-column: span 8 / span 8;
                }

                .media-context--full-width & {
                    position: relative;
                    padding-bottom: 73%;

                    .media-context__media-inner {
                        position: absolute;
                        top: 0;
                        left: 0;
                        width: 100%;
                    }
                }

                .media-context--full-width.media-context--single-slide & {
                    padding-bottom: 53%;
                }
            }

            @include breakpoint(large) {
                .media-context--full-width & {
                    padding-bottom: 68%;
                }

                .media-context--full-width.media-context--single-slide & {
                    padding-bottom: 53%;
                }
            }
        }

        &__carousel {
            width: 100%;
        }

        .glide + &__controls {
            margin-top: 0.738vh; // 813 / 6

            .media-context--full-width & {
                margin-top: 4.92vh; // 813 / 40
            }
        }

        &__controls {
            position: relative;
            z-index: 10;
            display: flex;
            justify-content: center;

            .media-context--full-width & {
                display: block;

                @include breakpoint(medium) {
                    // display: flex;
                    // flex-direction: row;
                    // justify-content: space-between;
                }
            }
        }

        &__bullets {
            display: flex;
            justify-content: center;

            .media-context--full-width & {
                justify-content: flex-start;
            }
        }

        &__bullets + .checkbox {
            margin-top: 20px;

            @include breakpoint(medium) {
                margin-top: 2.25vh;
            }
        }

        &__context {
            position: relative;
            height: 260px;

            @include breakpoint(medium) {
                height: auto;
            }

            .media-context--reverse & {
                @include breakpoint(medium) {
                    order: -1;
                }
            }

            .media-context--offset & {
                height: auto;

                @include breakpoint(medium) {
                    grid-column: span 4 / span 4;

                    display: flex;
                    flex-direction: column;
                    justify-content: space-between;
                }
            }
        }

        &__autoplay,
        .checkbox {
            display: none;

            .media-context--full-width & {
                display: flex;
                justify-content: flex-start;
            }
        }

        &__context-panel {
            opacity: 0;
            visibility: hidden;
            transition: $transition-default;
            position: absolute;
            top: 0;
            left: 0;

            @include breakpoint(medium) {
                width: 100%;
                height: 100%;
                display: flex;
                align-items: flex-end;

                .media-context--offset & {
                    align-items: flex-end;
                }
            }

            &--active {
                opacity: 1;
                visibility: visible;
            }
        }

        button {
            cursor: pointer;
        }

        &__image {
            position: relative;
            width: 100%;
            padding-bottom: 100%;
            background-color: transparent;
            border: 0;
            appearance: none;

            /* Native Aspect Ratio Mode for Offset Variant */
            &--true-aspect {
                > a {
                    position: absolute;
                    top: 0;
                    left: 0;
                    width: 100%;
                    height: 100%;
                    display: block;
                }

                picture {
                    display: block;
                    width: 100%;
                    height: 100%;
                }

                img,
                video.media-context__video {
                    object-fit: scale-down !important;
                    object-position: center !important;
                }
            }

            @include breakpoint(medium) {
                padding-bottom: 74%;
            }

            .media-context--full-width & {
                padding-bottom: 176%;

                @include breakpoint(medium) {
                    padding-bottom: 53%;
                }
            }

            .media-context--staggered & {
                @include breakpoint(medium) {
                    padding-bottom: 70%;
                }
            }

            .media-context--overflow & {
                padding-bottom: 0;

                img,
                video.media-context__video {
                    position: static;
                }
            }

            picture {
                &:nth-child(1) {
                    img {
                        .page--object & {
                            object-fit: contain;
                            object-position: center;
                            width: 100%;
                            height: 100%;

                            @include breakpoint(medium) {
                                width: auto;
                                // max-width: 100%;
                                height: 100%;
                            }
                        }
                    }
                }

                &:nth-child(2) {
                    img {
                        .page--object & {
                            object-fit: cover;
                        }
                    }
                }
            }

            img,
            video.media-context__video {
                position: absolute;
                top: 0;
                left: 0;
                width: 100%;
                height: 100%;
                object-fit: cover;
            }

            .vh--rel {
                position: absolute;
                top: 0;
                left: 0;
                width: 100%;
                height: 100%;

                @media only screen and (max-width: 480px) {
                    height: 100% !important;
                    pointer-events: none;

                    img {
                        height: 100% !important;
                    }
                }
            }
        }

        &__bullet {
            display: block;
            width: 24px;
            height: 24px;
            padding: 0;
            font-size: 0;
            color: map.get($layout-colors, color);
            background-color: map.get($layout-colors, accent);
            border: 5px solid map.get($layout-colors, color);
            border-radius: 100%;
            cursor: pointer;

            .dark-mode & {
                color: map.get($layout-dm-colors, color);
                background-color: map.get($layout-dm-colors, accent);
                border: 5px solid map.get($layout-dm-colors, color);
            }

            @include breakpoint(medium) {
                width: 1.667vw;
                height: 1.667vw;
                border: 0.347vw solid map.get($layout-colors, color);

                .dark-mode & {
                    border: 0.347vw solid map.get($layout-dm-colors, color);
                }
            }

            .media-context--full-width & {
                width: 46px;
                height: 46px;

                @include breakpoint(medium) {
                    width: 4.167vw;
                    height: 4.167vw;
                }
            }

            &--active {
                background-color: map.get($layout-colors, color);

                .dark-mode & {
                    background-color: map.get($layout-dm-colors, color);
                }
            }

            &:hover {
                background-color: map.get($layout-colors, ambiant);

                .dark-mode & {
                    background-color: map.get($layout-dm-colors, ambiant);
                }
            }
        }

        &__bullet + &__bullet {
            margin-left: 4px;

            @include breakpoint(medium) {
                margin-left: 0.278vw;
            }

            .media-context--full-width & {
                margin-left: 8px;

                @include breakpoint(medium) {
                    margin-left: 0.833vw;
                }
            }
        }

        &__caption {
            @include paragraph-style-3;

            position: absolute;
            right: 0;
            bottom: 0;
            width: 100%;
            padding: 18px;
            color: map.get($layout-colors, accent);
            font-weight: 300;
            background-color: map.get($layout-colors, ambiant);
            transition: $transition-default;

            @include breakpoint(medium) {
                max-height: 0;
                max-width: 50%;
                padding: 0 2.222vw; // 0 32px
                overflow: hidden;
                transform: translateY(100%);
            }

            &--active {
                @include breakpoint(medium) {
                    max-height: 20vh;
                    padding: 2vh 2.222vw; // 20px 32px
                }
            }
        }

        &__chevrons {
            display: flex;
            margin-top: 20px;

            @include breakpoint(medium) {
                display: block;
                margin-top: 0;
            }

            .media-context--overflow & {
                display: flex;
                padding-left: calc(map.get($grid-column-gutter, large) / 2);
                margin-bottom: 20px;
                @include breakpoint(medium) {
                    padding-left: 4.167vw;
                    margin-bottom: 3.69vh;
                }
            }

            .chevron-btn:first-child {
                svg {
                    transform: rotate(180deg) translateX(13%);
                }
            }

            .chevron-btn + .chevron-btn {
                margin-left: 14px;

                @include breakpoint(medium) {
                    margin-top: 1.845vh;
                    margin-left: 0;
                }

                .media-context--overflow & {
                    @include breakpoint(medium) {
                        margin-top: 0;
                        margin-left: 1.667vw;
                    }
                }
            }
        }

        &__mini-captions {
            position: relative;
            height: 90px;
            margin-top: 20px;

            @include breakpoint(medium) {
                margin-top: 0;
                height: 30%;
            }

            p {
                @include paragraph-style-3;
            }

            > div {
                @include breakpoint(medium) {
                    top: auto;
                    bottom: 0;
                    height: auto;
                }
            }
        }

        &__label {
            display: flex;
            align-items: center;

            @media only screen and (max-width: 480px) {
                display: none;
            }

            .icon-zoom {
                width: 20px;
                margin-right: 6px;

                .dark-mode & {
                    fill: $white;
                }

                @include breakpoint(medium) {
                    width: 1.389vw;
                    margin-right: 0.417vw;
                }
            }
        }

        + div:not(.meta-data-list) {
            margin-top: 40px; // 100

            @include breakpoint(medium) {
                margin-top: 10vh;
            }
        }

        + .meta-data-list {
            margin-top: 20px;

            @include breakpoint(medium) {
                margin-top: 12vh;
            }
        }

        .vh--message {
            @include subheading-style-4;
            background-color: $black;

            display: none;
        }

        .vh--none {
            &:hover {
                cursor: zoom-out;
            }
        }

        .horiztonal-curtain--loader {
            display: flex;
            align-items: center;
            justify-content: center;
            transition: 0.6s cubic-bezier(0.5, 0, 0.75, 0);
            max-height: 100vh;

            l-ring {
                opacity: 1;
                transition: $transition-default;
            }

            &.horizontal-curtain--inactive {
                max-height: 0;

                l-ring {
                    opacity: 0;
                }
            }
        }
    }

    .glide {
        .media-context--overflow & {
            padding: 0 calc(map.get($grid-column-gutter, large) / 2);

            @include breakpoint(medium) {
                padding: 0 4.167vw;
            }
        }

        &__track {
            .media-context--full-width & {
                overflow: visible;
            }

            .media-context--overflow & {
                overflow: visible;
            }
        }

        &__slides {
            .media-context--full-width & {
                overflow: visible;
            }
        }

        &__slide {
            display: block;

            .media-context--full-width & {
                overflow-y: visible;
            }
        }

        &__context {
            margin-bottom: 1.476vh;
        }

        &__small-context {
            margin-top: 1.476vh;

            .context__p {
                @include breakpoint(large) {
                    font-size: 1.1vw;
                }
            }
        }

        + .media-context__label {
            margin-top: 5px;

            @include breakpoint(large) {
                margin-top: 3.542vh;
            }
        }
    }
</style>
