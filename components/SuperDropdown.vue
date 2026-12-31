<template>
    <div
        class="super-dropdown"
        :class="[
            active ? 'super-dropdown--active' : '',
            `super-dropdown--${size}`,
            sort ? 'super-dropdown--sort' : '',
        ]"
        @mouseleave="active = false"
        @keydown.esc="handleEscape"
    >
        <button class="super-dropdown__btn" :aria-label="events ? $attrs['aria-label'] : undefined" :aria-expanded="active" @click="toggleActive()">
            <span class="super-dropdown__heading">
                {{ heading }}
            </span>
            <IconArrow class="super-dropdown__arrow" />
        </button>
        <div class="super-dropdown__drawer">
            <ActivityTag v-if="events" />
            <div
                v-if="events"
                style="
                    color: white;
                    font-family: 'Libre Franklin', sans-serif;
                    font-size: 0.85rem;
                    margin-bottom: 15px;
                "
            >
                Today's hours: {{ hours }}
            </div>
            <div v-if="events" v-for="(event, index) in events" class="super-dropdown__event">
                <div class="super-dropdown__event-heading" v-html="event.heading" />
                <div
                    class="super-dropdown__event-paragraph paragraph-style-3"
                    v-text="event.location"
                />
                <div class="super-dropdown__event-bottom">
                    <span v-if="event.time">
                        <div
                            class="super-dropdown__event-time paragraph-style-3"
                            v-text="event.time"
                        />
                        <!-- <ActivityTag /> -->
                    </span>
                    <a
                        v-if="
                            $route.fullPath ==
                                '/exhibitions/page-1?chronology=current&location=campus' ||
                            $route.fullPath ==
                                '/exhibitions/page-1?chronology=current&location=downtown'
                        "
                        class="btn btn--light btn--small"
                        :size="'small'"
                        v-text="event.button.title"
                        :href="event.button.url"
                        @click="toggleActive()"
                    />
                    <Btn
                        v-else-if="event.button"
                        :size="'small'"
                        :title="event.button.title"
                        :url="event.button.url"
                        @click="toggleActive()"
                    />
                </div>
            </div>
            <ul class="super-dropdown__ul" v-if="items">
                <li v-for="(item, index) in items">
                    <NuxtLink :to="item.url" target="_blank">{{ item.title }}</NuxtLink>
                </li>
            </ul>
            <slot v-if="sort" />
        </div>
    </div>
</template>

<script>
    export default {
        setup() {
            return {
                active: ref(false),
            };
        },
        props: {
            size: {
                type: String,
                required: false,
                default: 'medium',
            },
            heading: {
                type: String,
                required: true,
            },
            items: {
                type: Array,
                required: false,
            },
            events: {
                type: Object,
                required: false,
            },
            sort: {
                type: Boolean,
                required: false,
                default: false,
            },
            hours: {
                type: String,
                required: false,
                default: '',
            },
        },
        methods: {
            toggleActive() {
                this.active = !this.active;
            },
            handleEscape(e) {
                if (!this.active) return;

                e.preventDefault();
                e.stopPropagation();
                this.active = false;

                this.$nextTick(() => {
                    this.$el.querySelector('.super-dropdown__btn')?.focus();
                });
            },
        },
    };
</script>

<style lang="scss">
    @use 'sass:map';

    .super-dropdown {
        position: relative;
        z-index: 1;

        &--active {
            width: 100%;
            z-index: 11;

            @include breakpoint(medium) {
                width: auto;
            }
        }

        &--large {
            flex-grow: 1;

            @include breakpoint(large) {
                width: 27.222vw;

                .filter__drawer & {
                    width: auto;
                }
            }
        }

        &--sort {
            @include breakpoint(medium) {
                width: 100%;
            }
        }

        &__btn {
            display: inline-flex;
            justify-content: flex-end;
            align-items: center;
            padding: 10px 22px;
            background-color: map.get($layout-colors, color);
            border: 0;
            appearance: none;
            cursor: pointer;

            .dark-mode & {
                background-color: map.get($layout-dm-colors, color);
            }

            @include breakpoint(medium) {
                padding: 1vh 1.528vw;
            }

            .super-dropdown--large & {
                display: flex;
                justify-content: space-between;
                width: 100%;
                padding: 15px 16px;
                background-color: map.get($layout-colors, accent);
                border: 4px solid map.get($layout-colors, color);

                .dark-mode & {
                    background-color: map.get($layout-dm-colors, accent);
                    border: 4px solid map.get($layout-dm-colors, color);
                }

                @include breakpoint(large) {
                    padding: 2.214vh 1.667vw;
                    border: 0.278vw solid map.get($layout-colors, color);

                    .dark-mode & {
                        border: 0.278vw solid map.get($layout-dm-colors, color);
                    }
                }
            }

            .super-dropdown:hover &,
            .super-dropdown--active & {
                background-color: map.get($layout-colors, ambiant);

                .dark-mode & {
                    background-color: map.get($layout-dm-colors, ambiant);
                }
            }

            .super-dropdown--active & {
                width: 100%;

                @include breakpoint(medium) {
                    width: 300px;
                }

                @include breakpoint(large) {
                    width: 29.361vw;
                }
            }

            .super-dropdown--large.super-dropdown--active & {
                width: 100%;
            }
        }

        &__heading {
            @include paragraph-style-3;

            display: inline-flex;
            align-items: center;
            font-size: rem-calc(20px);
            font-weight: 700;
            color: map.get($layout-colors, accent);
            white-space: nowrap;

            .dark-mode & {
                color: map.get($layout-dm-colors, accent);
            }

            .super-dropdown:hover & {
                .dark-mode & {
                    color: map.get($layout-colors, accent);
                }
            }

            .super-dropdown--large & {
                color: map.get($layout-colors, color);

                .dark-mode & {
                    color: map.get($layout-dm-colors, color);
                }

                &::before {
                    @extend .activity-signal;

                    @include breakpoint(medium) {
                        font-size: 1.389vw; // 20px / 1440px
                    }

                    .filter__drawer & {
                        display: none;
                    }
                }
            }

            .super-dropdown--large.super-dropdown:hover & {
                color: map.get($layout-colors, accent);
            }

            .super-dropdown--sort & {
                &::before {
                    display: none;
                }
            }

            .closed & {
                &::before {
                    background-color: map.get($signal-colors, closed);
                }
            }

            .filter__drawer & {
                text-transform: capitalize;
            }
        }

        &__arrow {
            width: 28px;
            margin-left: 6px;
            fill: map.get($layout-colors, accent);
            transition: transform 0.2s $ease-default;

            @include breakpoint(medium) {
                width: 1.875vw;
                margin-left: 0.417vw;
            }

            .dark-mode & {
                fill: map.get($layout-dm-colors, accent);
            }

            .super-dropdown:hover & {
                fill: map.get($layout-colors, hover);
            }

            .super-dropdown--active & {
                transform: rotate(180deg);
            }

            .super-dropdown--large & {
                fill: map.get($layout-colors, color);

                .dark-mode & {
                    fill: map.get($layout-dm-colors, color);
                }
            }

            .super-dropdown--large.super-dropdown:hover & {
                fill: map.get($layout-colors, hover);
            }
        }

        &__drawer {
            position: absolute;
            z-index: 2;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 0 30px 24px 30px;
            background-color: map.get($layout-colors, color);
            transform: translateY(calc(100% - 0.5px));
            opacity: 0;
            visibility: hidden;

            .dark-mode & {
                background-color: map.get($layout-dm-colors, color);
            }

            @include breakpoint(large) {
                padding: 0 3.69vh 1.667vw 3.69vh;
            }

            .super-dropdown--active & {
                opacity: 1;
                visibility: visible;
            }

            .super-dropdown--large & {
                padding: 24px 16px;
                background-color: map.get($layout-colors, accent);
                border: 4px solid map.get($layout-colors, color);
                border-top: 0;

                .dark-mode & {
                    background-color: map.get($layout-dm-colors, accent);
                    border: 4px solid map.get($layout-dm-colors, color);
                }

                @include breakpoint(large) {
                    padding: 1.667vw 3.69vh;
                    border: 0.278vw solid map.get($layout-colors, color);
                    border-top: 0;

                    .dark-mode & {
                        border: 0.278vw solid map.get($layout-dm-colors, color);
                        border-top: 0;
                    }
                }

                > .activity-tag {
                    // top: 24px;
                    // right: 16px;

                    // @include breakpoint(large) {
                    //   top: 1.667vw;
                    //   right: 3.69vh;
                    // }
                    margin-bottom: 2.25vh;
                }
            }

            .super-dropdown:hover &,
            .super-dropdown--active & {
                background-color: map.get($layout-colors, ambiant);

                .dark-mode & {
                    background-color: map.get($layout-dm-colors, ambiant);
                }
            }
        }

        &__event {
            color: map.get($layout-colors, color);

            .dark-mode & {
                color: map.get($layout-dm-colors, color);
            }

            .super-dropdown--large.super-dropdown:hover & {
                color: map.get($layout-colors, accent);
            }
        }

        &__event + &__event {
            margin-top: 2vh;
        }

        &__event-heading {
            @extend .paragraph-style-2;

            font-weight: 700;
            color: inherit;
        }

        // &__event-paragraph {
        //     text-transform: capitalize;
        // }

        &__event-bottom {
            margin-top: 0.8vh;
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
            align-items: flex-start;

            @include breakpoint(large) {
                flex-direction: row;
                justify-content: space-between;
                align-items: center;
            }

            span {
                display: flex;
                align-items: center;
            }

            span + .btn {
                margin-top: 14px;

                @include breakpoint(large) {
                    margin-top: 0;
                }
            }

            .btn:hover {
                color: map.get($layout-colors, color);
                background-color: map.get($layout-colors, hover);

                .dark-mode & {
                    color: map.get($layout-colors, color);
                    background-color: map.get($layout-colors, hover);
                }
            }
        }

        // &__event-time {
        //   .closed & {
        //     display: none;
        //   }
        // }

        &__event-time + .activity-tag {
            margin-left: 8px;

            @include breakpoint(large) {
                margin-left: 0.556vw;
            }

            .closed & {
                margin-left: 0;
            }
        }

        &__ul {
            @extend .list-style-3;

            text-align: right;

            a {
                text-decoration: none;
                color: map.get($layout-colors, accent);

                .dark-mode & {
                    color: map.get($layout-dm-colors, accent);
                }

                .super-dropdown:hover & {
                    .dark-mode & {
                        color: map.get($layout-colors, accent);
                    }
                }

                &:hover,
                &:focus-visible {
                    color: map.get($layout-colors, hover);

                    .dark-mode & {
                        color: $white;
                    }

                    .super-dropdown:hover & {
                        .dark-mode & {
                            color: $white;
                        }
                    }
                }
            }
        }

        &__event-time.paragraph-style-3 {
            @include breakpoint(large) {
                font-size: 1.025vw; // OVERRIDE required because we're having challenging spacing with new time format
            }
        }
    }
</style>
