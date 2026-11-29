<template>
    <div 
        class="m-auto cursor-pointer lucien-card measure-card" 
        :class="'measure-' + (type || 'house')" 
        style="min-width: 17.5rem;" 
        @click="$emit('show-detail')"
    >
        <div class="lucien-card-inner d-flex flex-column justify-content-between p-4">
            <!-- Card Header: Title & Icon Avatar -->
            <div class="card-header-bar d-flex align-items-center gap-2 mb-3">
                <div class="icon-avatar d-flex align-items-center justify-content-center rounded-3 flex-shrink-0">
                    <i class="bi" :class="titleIcon"/>
                </div>
                <h3 class="mb-0 card-title fw-bold text-truncate">{{ title }}</h3>
            </div>

            <!-- Hero Metric: Current Power Consumption/Production -->
            <div class="text-end my-2">
                <div class="metric-label text-secondary text-uppercase mb-1">Potência Atual</div>
                <div class="d-flex align-items-baseline justify-content-end" :class="(data?.Power ?? 0) === 0 ? 'opacity-40' : ''">
                    <h1 class="mb-0 power-value text-monospace fw-bold status-transition" :class="statusClass">
                        {{ dataPowerEffect.toFixed(0) }}
                    </h1>
                    <span class="power-unit ms-2 fw-semibold status-transition" :class="statusClass ? statusClass : 'text-measure'">
                        W
                    </span>
                </div>
            </div>

            <!-- Sub-Metrics List (Today, Month, Total) -->
            <div class="totals-section mt-3 pt-3 border-top border-secondary border-opacity-15 d-flex flex-column gap-2.5" v-if="showTotalToday || showTotalMonth || showTotal">
                
                <!-- Total Hoje -->
                <div class="total-block" v-if="showTotalToday">
                    <div class="total-label text-end text-secondary text-uppercase fw-semibold mb-1">Total Hoje</div>
                    <div class="total-values-grid text-monospace fw-bold" :class="(data?.Today ?? 0) === 0 ? 'opacity-40' : ''">
                        <div class="col-kwh d-flex align-items-baseline justify-content-end">
                            <span class="value-kwh">{{ (data?.Today ?? 0).toFixed(3) }}</span>
                            <span class="unit-kwh text-measure">kWh</span>
                        </div>
                        <div class="col-divider text-center">
                            <span class="divider-bar">|</span>
                        </div>
                        <div class="col-price d-flex align-items-baseline justify-content-end">
                            <span class="value-price">{{ (data?.TodayPrice ?? 0).toFixed(2) }}</span>
                            <span class="unit-price text-warning">€</span>
                        </div>
                    </div>
                </div>

                <!-- Total Mês -->
                <div class="total-block" v-if="showTotalMonth">
                    <div class="total-label text-end text-secondary text-uppercase fw-semibold mb-1">Total Mês</div>
                    <div class="total-values-grid text-monospace fw-bold" :class="(data?.Month ?? 0) === 0 ? 'opacity-40' : ''">
                        <div class="col-kwh d-flex align-items-baseline justify-content-end">
                            <span class="value-kwh">{{ (data?.Month ?? 0).toFixed(0) }}</span>
                            <span class="unit-kwh text-measure">kWh</span>
                        </div>
                        <div class="col-divider text-center">
                            <span class="divider-bar">|</span>
                        </div>
                        <div class="col-price d-flex align-items-baseline justify-content-end">
                            <span class="value-price">{{ (data?.MonthPrice ?? 0).toFixed(2) }}</span>
                            <span class="unit-price text-warning">€</span>
                        </div>
                    </div>
                </div>

                <!-- Total Geral -->
                <div class="total-block total-block-highlight" v-if="showTotal">
                    <div class="total-label text-end text-secondary text-uppercase fw-semibold mb-1">Total</div>
                    <div class="total-values-grid text-monospace fw-bold" :class="(data?.Total ?? 0) === 0 ? 'opacity-40' : ''">
                        <div class="col-kwh d-flex align-items-baseline justify-content-end">
                            <span class="value-kwh">{{ (data?.Total ?? 0).toFixed(0) }}</span>
                            <span class="unit-kwh text-measure">kWh</span>
                        </div>
                        <div class="col-divider text-center">
                            <span class="divider-bar">|</span>
                        </div>
                        <div class="col-price d-flex align-items-baseline justify-content-end">
                            <span class="value-price price-total">{{ (data?.TotalPrice ?? 0).toFixed(2) }}</span>
                            <span class="unit-price text-warning">€</span>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>
</template>

<script>
import gsap from "gsap";

export default {
    name: 'PowerStatus',
    props: {
        type: {type: String, default: 'house'},
        data: {type: Object},
        title: {type: String, default: ''},
        titleIcon: {type: String, default: ''},
        warningThreshold: {type: Number, default: 0},
        dangerThreshold: {type: Number, default: 0},
        contractedPower: {type: Number, default: 0},
        showTotalToday: {type: Boolean, default: true},
        showTotalMonth: {type: Boolean, default: true},
        showTotal: {type: Boolean, default: true},
    },
    emits: ['show-detail'],
    computed: {
        statusClass() {
            if (!this.contractedPower || !this.data || (this.data?.Power ?? 0) === 0) return '';

            const usagePercent = ((this.data?.Power ?? 0) / this.contractedPower) * 100;

            if (this.dangerThreshold > 0 && usagePercent >= this.dangerThreshold) {
                return 'text-danger blink-1';
            } else if (this.warningThreshold > 0 && usagePercent >= this.warningThreshold) {
                return 'text-warning';
            }

            return '';
        }
    },
    data() {
        return {
            dataPowerEffect: 0,
        }
    },
    watch: {
        data(data) {
            gsap.to(this, {duration: 6, dataPowerEffect: Number(data?.Power ?? 0) || 0})
        }
    },
}
</script>

<style scoped>
/* Measure Type Color Palettes */
.measure-house {
    --measure-color: #38bdf8;
    --measure-color-rgb: 56, 189, 248;
}

.measure-solar {
    --measure-color: #fbbf24;
    --measure-color-rgb: 251, 191, 36;
}

.measure-car1 {
    --measure-color: #34d399;
    --measure-color-rgb: 52, 211, 153;
}

.measure-car2 {
    --measure-color: #c084fc;
    --measure-color-rgb: 192, 132, 252;
}

/* Card Container & Ambient Lighting */
.measure-card {
    position: relative;
    padding: 1px;
    background: linear-gradient(180deg, rgba(var(--measure-color-rgb, 56, 189, 248), 0.5) 0%, rgba(255, 255, 255, 0.03) 100%);
    border-radius: 1.5rem;
    overflow: hidden;
    transition: transform 0.25s ease, box-shadow 0.25s ease;
    box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5), 0 0 18px -4px rgba(var(--measure-color-rgb, 56, 189, 248), 0.18);
}

.measure-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 15px 30px -5px rgba(0, 0, 0, 0.6), 0 0 25px 0px rgba(var(--measure-color-rgb, 56, 189, 248), 0.32);
}

.lucien-card-inner {
    background: linear-gradient(180deg, #131b38 0%, #090e24 100%);
    border-radius: calc(1.5rem - 1px);
    height: 100%;
}

.cursor-pointer {
    cursor: pointer;
}

/* Header Avatar & Typography */
.card-header-bar {
    min-height: 2.5rem;
}

.icon-avatar {
    width: 2.5rem;
    height: 2.5rem;
    background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.15);
    border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.3);
    color: var(--measure-color);
    font-size: 1.25rem;
}

.card-title {
    color: #f8fafc;
    font-size: 1.35rem;
    letter-spacing: -0.01em;
}

/* Power Display */
.metric-label {
    font-size: 0.72rem;
    letter-spacing: 0.06em;
    font-weight: 600;
}

.power-value {
    font-size: 3.5rem;
    line-height: 1;
    color: #ffffff;
}

.power-unit {
    font-size: 1.35rem;
}

.text-measure {
    color: var(--measure-color) !important;
}

/* Sub-Metrics Total Blocks */
.total-block {
    line-height: 1.35;
    transition: all 0.2s ease;
}

.total-block-highlight {
    background: rgba(245, 158, 11, 0.05);
    border: 1px solid rgba(245, 158, 11, 0.16);
    border-radius: 0.75rem;
    padding: 0.35rem 0.65rem;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.total-label {
    font-size: 0.76rem;
    letter-spacing: 0.06em;
}

.total-values-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 1rem minmax(0, 1.15fr);
    align-items: baseline;
    font-size: 1.6rem;
    line-height: 1.25;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
}

.col-kwh {
    min-width: 0;
}

.value-kwh {
    color: #ffffff;
    font-feature-settings: "tnum";
    font-variant-numeric: tabular-nums;
}

.unit-kwh {
    font-size: 0.95rem;
    font-weight: 600;
    margin-left: 0.35rem;
    min-width: 2.6rem;
    text-align: left;
    flex-shrink: 0;
}

.col-divider {
    display: flex;
    justify-content: center;
    align-items: center;
    user-select: none;
}

.divider-bar {
    font-size: 1.35rem;
    font-weight: 300;
    color: rgba(255, 255, 255, 0.2);
}

.col-price {
    min-width: 0;
}

.value-price {
    font-size: 1.85rem;
    font-weight: 800;
    letter-spacing: -0.02em;
    color: white;
    background: linear-gradient(180deg, #ffffff 0%, #ffffff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    filter: drop-shadow(0 2px 4px rgba(234, 179, 8, 0.25));
    font-feature-settings: "tnum";
    font-variant-numeric: tabular-nums;
    line-height: 1;
}

.price-total {
    font-size: 2.05rem;
    font-weight: 800;
    filter: drop-shadow(0 2px 6px rgba(234, 179, 8, 0.38));
}

.unit-price {
    font-size: 1.05rem;
    font-weight: 800;
    margin-left: 0.25rem;
    min-width: 0.95rem;
    text-align: left;
    flex-shrink: 0;
    color: #f59e0b !important;
    text-shadow: 0 1px 3px rgba(245, 158, 11, 0.3);
}

.opacity-40 {
    opacity: 0.4;
}

.text-warning {
    color: #ffda6a !important;
}

.text-monospace {
    font-family: "Chivo Mono", monospace;
    font-optical-sizing: auto;
    font-weight: 600;
    font-style: normal;
}

.status-transition {
    transition: color 0.5s ease;
}

.text-warning-status {
    color: #ffda6a !important;
}

.text-danger-status {
    color: #dc3545 !important;
}

.blink-1 {
    -webkit-animation: blink-1 1s infinite both;
    animation: blink-1 1s infinite both;
}

@-webkit-keyframes blink-1 {
    0%,
    50%,
    100% {
        opacity: 1;
    }
    25%,
    75% {
        opacity: 0;
    }
}

@keyframes blink-1 {
    0%,
    50%,
    100% {
        opacity: 1;
    }
    25%,
    75% {
        opacity: 0;
    }
}
</style>