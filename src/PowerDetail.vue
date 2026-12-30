<template>
  <div class="flex-fill d-flex flex-column p-3 p-md-4 overflow-hidden power-detail-container" :class="'measure-' + (type || 'house')">
    <!-- REDESIGNED HEADER BAR & HERO KPIS -->
    <div class="mb-3 header-section">
      <!-- Row 1: App Navigation, Page Identity & Quick Actions -->
      <div class="header-nav-bar d-flex align-items-center justify-content-between gap-3 mb-2.5">
        <!-- Left: Back Button + Title Block -->
        <div class="d-flex align-items-center gap-2.5 min-w-0">
          <button type="button" class="btn btn-back d-flex align-items-center gap-2 flex-shrink-0" @click="$emit('close')">
            <i class="bi bi-arrow-left back-icon"></i> <span>Voltar</span>
          </button>

          <div class="title-block d-flex align-items-center gap-2 min-w-0">
            <i class="bi title-icon flex-shrink-0" :class="titleIcon"/>
            <div class="title-text-block min-w-0">
              <div class="page-eyebrow text-uppercase text-truncate">{{ isCarSession ? 'Histórico de Carregamento' : 'Histórico de Consumo' }}</div>
              <h2 class="mb-0 page-title fw-bold text-light text-truncate">{{ title }}</h2>
            </div>
          </div>
        </div>

        <!-- Right: Single compact KPI strip (same row as back button & title) -->
        <div class="header-kpis-grid">
        <!-- Car Sessions KPIs -->
        <template v-if="isCarSession">
          <!-- KPI 1: Sessions Count -->
          <div class="kpi-hero-card d-flex align-items-center gap-2.5 rounded-3">
            <div class="kpi-hero-content d-flex flex-column justify-content-center min-w-0">
              <span class="kpi-hero-label text-secondary text-uppercase fw-semibold text-truncate">{{ kpiSessionsLabel }}</span>
              <div class="d-flex align-items-baseline gap-1.5 lh-1">
                <span v-if="loading" class="kpi-hero-loading opacity-50">--</span>
                <template v-else>
                  <span class="kpi-hero-val text-light fw-bold text-monospace">{{ sessions.length }}</span>
                  <span class="kpi-hero-unit text-measure fw-bold">{{ sessions.length === 1 ? 'sessão' : 'sessões' }}</span>
                </template>
              </div>
            </div>
          </div>

          <!-- KPI 2: Total Energy -->
          <div class="kpi-hero-card d-flex align-items-center gap-2.5 rounded-3">
            <div class="kpi-hero-content d-flex flex-column justify-content-center min-w-0">
              <span class="kpi-hero-label text-secondary text-uppercase fw-semibold text-truncate">{{ kpiTotalLabel }}</span>
              <div class="d-flex align-items-baseline gap-1.5 lh-1">
                <span v-if="loading" class="kpi-hero-loading opacity-50">--</span>
                <template v-else>
                  <span class="kpi-hero-val text-light fw-bold text-monospace">{{ formatKpiTotal(sessionsTotalKwh) }}</span>
                  <span class="kpi-hero-unit text-measure fw-bold">kWh</span>
                </template>
              </div>
            </div>
          </div>

          <!-- KPI 3: Total Cost -->
          <div class="kpi-hero-card d-flex align-items-center gap-2.5 rounded-3">
            <div class="kpi-hero-content d-flex flex-column justify-content-center min-w-0">
              <span class="kpi-hero-label text-secondary text-uppercase fw-semibold text-truncate">{{ kpiCostLabel }}</span>
              <div class="d-flex align-items-baseline gap-1.5 lh-1">
                <span v-if="loading" class="kpi-hero-loading opacity-50">--</span>
                <template v-else>
                  <span class="kpi-hero-val text-warning fw-bold text-monospace">{{ sessionsTotalCost.toFixed(2) }}</span>
                  <span class="kpi-hero-unit text-warning fw-bold">€</span>
                </template>
              </div>
            </div>
          </div>
        </template>

        <!-- Consumption History KPIs -->
        <template v-else>
          <!-- KPI 1: Total Energy -->
          <div class="kpi-hero-card d-flex align-items-center gap-2.5 rounded-3">
            <div class="kpi-hero-content d-flex flex-column justify-content-center min-w-0">
              <span class="kpi-hero-label text-secondary text-uppercase fw-semibold text-truncate">{{ kpiTotalLabel }}</span>
              <div class="d-flex align-items-baseline gap-1.5 lh-1">
                <span v-if="graphLoading" class="kpi-hero-loading opacity-50">--</span>
                <template v-else>
                  <span class="kpi-hero-val text-light fw-bold text-monospace">{{ formatKpiTotal(graphTotalKwh) }}</span>
                  <span class="kpi-hero-unit text-measure fw-bold">kWh</span>
                </template>
              </div>
            </div>
          </div>

          <!-- KPI 2: Total Cost -->
          <div class="kpi-hero-card d-flex align-items-center gap-2.5 rounded-3">
            <div class="kpi-hero-content d-flex flex-column justify-content-center min-w-0">
              <span class="kpi-hero-label text-secondary text-uppercase fw-semibold text-truncate">{{ kpiCostLabel }}</span>
              <div class="d-flex align-items-baseline gap-1.5 lh-1">
                <span v-if="graphLoading" class="kpi-hero-loading opacity-50">--</span>
                <template v-else>
                  <span class="kpi-hero-val text-warning fw-bold text-monospace">{{ graphTotalCost.toFixed(2) }}</span>
                  <span class="kpi-hero-unit text-warning fw-bold">€</span>
                </template>
              </div>
            </div>
          </div>

          <!-- KPI 3: Peak Consumption -->
          <div class="kpi-hero-card d-flex align-items-center gap-2.5 rounded-3">
            <div class="kpi-hero-content d-flex flex-column justify-content-center min-w-0">
              <span class="kpi-hero-label text-secondary text-uppercase fw-semibold text-truncate">{{ kpiPeakLabel }}</span>
              <div class="d-flex align-items-baseline gap-1.5 lh-1">
                <span v-if="graphLoading" class="kpi-hero-loading opacity-50">--</span>
                <template v-else>
                  <span class="kpi-hero-val text-light fw-bold text-monospace">{{ graphPeakDay ? formatKpiPeak(graphPeakDay.powerKwh) : '0' }}</span>
                  <span class="kpi-hero-unit text-measure fw-bold">kWh</span>
                  <span v-if="graphPeakDay" class="kpi-hero-sub text-secondary small ms-1 text-truncate">{{ graphPeakDay.formattedShortDate }}</span>
                </template>
              </div>
            </div>
          </div>
        </template>
        </div>

        <!-- Mock Indicator -->
        <span v-if="isUsingMockData || isMockActive" class="badge badge-mock-indicator d-inline-flex align-items-center gap-1.5 px-2.5 py-1.5 rounded-pill flex-shrink-0" title="A apresentar dados simulados">
          <i class="bi bi-stars text-warning"></i>
          <span>Mock</span>
        </span>
      </div>
    </div>

    <!-- CAR1 / CAR2 VIEW (Charging Sessions History - Row Cards Table-Style) -->
    <div v-if="isCarSession" class="flex-fill d-flex flex-column overflow-hidden car-view-container">
      
      <!-- Sessions Cards Column (Full width & scrollable) -->
      <div class="flex-fill overflow-hidden d-flex flex-column">
        <div class="lucien-card flex-fill overflow-hidden d-flex flex-column">
            
            <!-- Header Bar with Period Filter & Date Stepper (Matching Consumption History Style) -->
            <div class="chart-header-toolbar p-2.5 p-md-3 border-bottom border-secondary border-opacity-25 flex-shrink-0">
              <div class="chart-header-grid">
                
                <!-- LEFT ZONE: Card Header Title & Period Filter Selectors -->
                <div class="header-zone header-zone-left d-flex align-items-center gap-2 gap-sm-3 flex-wrap">
                  <!-- Period Selectors (Hoje | Mês | Ano) -->
                  <div class="btn-group btn-group-sm period-filter-group" role="group">
                    <button 
                      type="button" 
                      class="btn btn-period-tab"
                      :class="selectedPeriod === 'today' ? 'active' : ''"
                      @click="setPeriodType('today')"
                    >
                      Hoje
                    </button>
                    <button 
                      type="button" 
                      class="btn btn-period-tab" 
                      :class="selectedPeriod === 'month' ? 'active' : ''"
                      @click="setPeriodType('month')"
                    >
                      Mês
                    </button>
                    <button 
                      type="button" 
                      class="btn btn-period-tab" 
                      :class="selectedPeriod === 'year' ? 'active' : ''"
                      @click="setPeriodType('year')"
                    >
                      Ano
                    </button>
                  </div>
                </div>

                <!-- RIGHT ZONE: Specific Month / Year Navigation Stepper -->
                <div class="header-zone header-zone-center d-flex align-items-center justify-content-end gap-2">
                  <!-- Small Refresh Button -->
                  <button type="button" class="btn btn-refresh-sm" @click="refreshData" :disabled="loading || graphLoading" title="Atualizar" aria-label="Atualizar">
                    <i class="bi bi-arrow-clockwise" :class="(loading || graphLoading) ? 'spin' : ''"></i>
                  </button>
                  <!-- Month Stepper (Visible in month mode) -->
                  <div v-if="selectedPeriod === 'month'" class="period-stepper-control d-flex align-items-center rounded-3">
                    <button type="button" class="btn btn-stepper" @click="prevMonth" title="Mês anterior">
                      <i class="bi bi-chevron-left"></i>
                    </button>
                    <span class="stepper-label px-2 text-light fw-bold text-capitalize text-nowrap">{{ monthTitle }}</span>
                    <button type="button" class="btn btn-stepper" @click="nextMonth" title="Próximo mês">
                      <i class="bi bi-chevron-right"></i>
                    </button>
                  </div>

                  <!-- Year Stepper (Visible in year mode) -->
                  <div v-else-if="selectedPeriod === 'year'" class="period-stepper-control d-flex align-items-center rounded-3">
                    <button type="button" class="btn btn-stepper" @click="prevYear" title="Ano anterior">
                      <i class="bi bi-chevron-left"></i>
                    </button>
                    <span class="stepper-label px-2 text-light fw-bold text-nowrap">{{ selectedYear }}</span>
                    <button type="button" class="btn btn-stepper" @click="nextYear" title="Próximo ano">
                      <i class="bi bi-chevron-right"></i>
                    </button>
                  </div>

                  <!-- Today Date Indicator (Visible in today mode) -->
                  <div v-else class="period-stepper-control d-flex align-items-center px-3 rounded-3">
                    <i class="bi bi-calendar-check text-measure me-1.5 opacity-75"></i>
                    <span class="stepper-label text-light fw-bold text-nowrap">{{ todayTitle }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Loading State -->
            <div v-if="loading" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5">
              <div class="spinner-border text-measure mb-3" role="status"></div>
              <p class="text-secondary mb-0 fs-6">A carregar histórico de sessões...</p>
            </div>

            <!-- Error State -->
            <div v-else-if="error" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5 px-3 text-center">
              <i class="bi bi-exclamation-triangle text-warning fs-1 mb-2"></i>
              <p class="text-danger mb-3 fs-6">{{ error }}</p>
              <div class="d-flex gap-2 flex-wrap justify-content-center">
                <button class="btn btn-measure btn-sm px-4 rounded-3 d-flex align-items-center gap-2" @click="fetchSessions">
                  <i class="bi bi-arrow-clockwise"></i> <span>Tentar novamente</span>
                </button>
                <button class="btn btn-measure-outline btn-sm px-4 rounded-3 d-flex align-items-center gap-2" @click="loadMockSessions">
                  <i class="bi bi-database-fill-gear"></i> <span>Carregar Dados Mock</span>
                </button>
              </div>
            </div>

            <!-- Empty State -->
            <div v-else-if="sessions.length === 0" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5 text-center">
              <div class="empty-icon-circle mb-3 d-flex align-items-center justify-content-center rounded-circle">
                <i class="bi bi-inbox fs-2 text-secondary"></i>
              </div>
              <h5 class="text-light fw-semibold mb-1">Sem sessões registadas</h5>
              <p class="text-secondary mb-3 small">As sessões de carregamento do veículo aparecerão aqui.</p>
              <button class="btn btn-measure-outline btn-sm px-4 rounded-3 d-flex align-items-center gap-2" @click="loadMockSessions">
                <i class="bi bi-database-fill-gear"></i> <span>Carregar Dados Mock</span>
              </button>
            </div>

            <!-- Sessions Cards in Rows (Table-like Row Cards) -->
            <div v-else class="sessions-scroll-container flex-fill overflow-auto p-3">
              
              <!-- Column Header Bar -->
              <div class="session-row-header d-grid mb-2 px-3 text-uppercase text-secondary">
                <div>Sessão</div>
                <div>Estado & Duração</div>
                <div class="text-end">Energia</div>
                <div class="text-end">Potência Máx</div>
                <div class="text-end">Custo Total</div>
              </div>

              <!-- List of Row Cards -->
              <div class="sessions-rows-list d-flex flex-column gap-2">
                <div v-for="session in sessions" :key="session.id" class="session-row-card">
                  
                  <!-- Col 1: Date & Time / Station Icon -->
                  <div class="session-col-primary d-flex align-items-center gap-2.5">
                    <div class="session-status-avatar d-flex align-items-center justify-content-center rounded-2 flex-shrink-0" :class="!session.endTime ? 'avatar-charging' : 'avatar-completed'">
                      <i class="bi" :class="!session.endTime ? 'bi-lightning-charge-fill' : 'bi-ev-station'"></i>
                    </div>
                    <div class="session-datetime-info mx-3">
                      <div class="session-date-text fw-bold text-light">{{ formatDate(session.startTime) }}</div>
                    </div>
                  </div>

                  <!-- Col 2: Status / Duration -->
                  <div class="session-col-status d-flex align-items-center">
                    <span v-if="!session.endTime" class="badge badge-charging-active d-inline-flex align-items-center gap-1.5">
                      <span class="active-pulse-dot"></span> Em curso
                    </span>
                    <span v-else class="badge badge-duration-pill d-inline-flex align-items-center gap-1">
                      <i class="bi bi-stopwatch text-secondary"></i> {{ formatDuration(session.durationSeconds) }}
                    </span>
                  </div>

                  <!-- Col 3: Energy (kWh) -->
                  <div class="session-col-metric session-col-energy text-end">
                    <div class="metric-value-wrap">
                      <span class="val-primary text-light text-monospace">{{ session.energyKwh.toFixed(3) }}</span>
                      <span class="val-unit text-measure ms-1">kWh</span>
                    </div>
                  </div>

                  <!-- Col 4: Max Power (kW / W) -->
                  <div class="session-col-metric session-col-power text-end">
                    <div class="metric-value-wrap">
                      <span class="val-primary text-light text-monospace">{{ session.maxWatts >= 1000 ? (session.maxWatts / 1000).toFixed(1) : session.maxWatts.toFixed(0) }}</span>
                      <span class="val-unit text-secondary ms-1">{{ session.maxWatts >= 1000 ? 'kW' : 'W' }}</span>
                    </div>
                  </div>

                  <!-- Col 5: Total Cost (€) -->
                  <div class="session-col-metric session-col-cost text-end">
                    <div class="metric-value-wrap">
                      <span class="val-primary val-cost-primary text-monospace">{{ (session.totalPrice > 0 && session.totalPrice < 0.01) ? session.totalPrice.toFixed(4) : session.totalPrice.toFixed(2) }}</span>
                      <span class="val-unit val-cost-unit ms-1">€</span>
                    </div>
                  </div>

                </div>
              </div>

            </div>

        </div>
      </div>
    </div>

    <!-- DEFAULT VIEW (HOUSE / SOLAR / OTHERS) - Real Dynamic Consumption History Chart -->
    <div v-else class="row flex-fill overflow-hidden default-view-container">
      <!-- SVG Consumption Chart Column (Full Width) -->
      <div class="col-12 h-100 d-flex flex-column overflow-hidden">
        <div class="lucien-card flex-fill overflow-hidden d-flex flex-column">
            
            <!-- Chart Header: Title + Period Selectors + Specific Month/Year -->
            <div class="chart-header-toolbar p-2.5 p-md-3 border-bottom border-secondary border-opacity-25 flex-shrink-0">
              <div class="chart-header-grid">
                
                <!-- LEFT ZONE: Card Header Title & Period Filter Selectors -->
                <div class="header-zone header-zone-left d-flex align-items-center gap-2 gap-sm-3 flex-wrap">
                  <!-- Period Selectors (Hoje | Mês | Ano) -->
                  <div class="btn-group btn-group-sm period-filter-group" role="group">
                    <button 
                      type="button" 
                      class="btn btn-period-tab"
                      :class="selectedPeriod === 'today' ? 'active' : ''"
                      @click="setPeriodType('today')"
                    >
                      Hoje
                    </button>
                    <button 
                      type="button" 
                      class="btn btn-period-tab" 
                      :class="selectedPeriod === 'month' ? 'active' : ''"
                      @click="setPeriodType('month')"
                    >
                      Mês
                    </button>
                    <button 
                      type="button" 
                      class="btn btn-period-tab" 
                      :class="selectedPeriod === 'year' ? 'active' : ''"
                      @click="setPeriodType('year')"
                    >
                      Ano
                    </button>
                  </div>
                </div>

                <!-- RIGHT ZONE: Specific Month / Year Navigation Stepper -->
                <div class="header-zone header-zone-center d-flex align-items-center justify-content-end gap-2">
                  <!-- Small Refresh Button -->
                  <button type="button" class="btn btn-refresh-sm" @click="refreshData" :disabled="loading || graphLoading" title="Atualizar" aria-label="Atualizar">
                    <i class="bi bi-arrow-clockwise" :class="(loading || graphLoading) ? 'spin' : ''"></i>
                  </button>
                  <!-- Month Stepper (Visible in month mode) -->
                  <div v-if="selectedPeriod === 'month'" class="period-stepper-control d-flex align-items-center rounded-3">
                    <button type="button" class="btn btn-stepper" @click="prevMonth" title="Mês anterior">
                      <i class="bi bi-chevron-left"></i>
                    </button>
                    <span class="stepper-label px-2 text-light fw-bold text-capitalize text-nowrap">{{ monthTitle }}</span>
                    <button type="button" class="btn btn-stepper" @click="nextMonth" title="Próximo mês">
                      <i class="bi bi-chevron-right"></i>
                    </button>
                  </div>

                  <!-- Year Stepper (Visible in year mode) -->
                  <div v-else-if="selectedPeriod === 'year'" class="period-stepper-control d-flex align-items-center rounded-3">
                    <button type="button" class="btn btn-stepper" @click="prevYear" title="Ano anterior">
                      <i class="bi bi-chevron-left"></i>
                    </button>
                    <span class="stepper-label px-2 text-light fw-bold text-nowrap">{{ selectedYear }}</span>
                    <button type="button" class="btn btn-stepper" @click="nextYear" title="Próximo ano">
                      <i class="bi bi-chevron-right"></i>
                    </button>
                  </div>

                  <!-- Today Date Indicator (Visible in today mode) -->
                  <div v-else class="period-stepper-control d-flex align-items-center px-3 rounded-3">
                    <i class="bi bi-calendar-check text-measure me-1.5 opacity-75"></i>
                    <span class="stepper-label text-light fw-bold text-nowrap">{{ todayTitle }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Loading State -->
            <div v-if="graphLoading" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5">
              <div class="spinner-border text-measure mb-3" role="status"></div>
              <p class="text-secondary mb-0 fs-6">A carregar histórico de consumo...</p>
            </div>

            <!-- Error State -->
            <div v-else-if="graphError" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5 px-3 text-center">
              <i class="bi bi-exclamation-triangle text-warning fs-1 mb-2"></i>
              <p class="text-danger mb-3 fs-6">{{ graphError }}</p>
              <div class="d-flex gap-2 flex-wrap justify-content-center">
                <button class="btn btn-measure btn-sm px-4 rounded-3 d-flex align-items-center gap-2" @click="fetchConsumptionGraph">
                  <i class="bi bi-arrow-clockwise"></i> <span>Tentar novamente</span>
                </button>
                <button class="btn btn-measure-outline btn-sm px-4 rounded-3 d-flex align-items-center gap-2" @click="loadMockGraph">
                  <i class="bi bi-database-fill-gear"></i> <span>Carregar Dados Mock</span>
                </button>
              </div>
            </div>

            <!-- Empty State -->
            <div v-else-if="graphData.length === 0" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5 text-center">
              <div class="empty-icon-circle mb-3 d-flex align-items-center justify-content-center rounded-circle">
                <i class="bi bi-graph-down fs-2 text-secondary"></i>
              </div>
              <h5 class="text-light fw-semibold mb-1">Sem dados registados</h5>
              <p class="text-secondary mb-3 small">Não foram encontradas medições para o período selecionado.</p>
              <button class="btn btn-measure-outline btn-sm px-4 rounded-3 d-flex align-items-center gap-2" @click="loadMockGraph">
                <i class="bi bi-database-fill-gear"></i> <span>Carregar Dados Mock</span>
              </button>
            </div>

            <!-- Chart Content -->
            <div v-else class="chart-body-wrapper flex-fill d-flex flex-column p-2.5 p-sm-3 overflow-hidden justify-content-between">
              
              <!-- Interactive Floating / Pinned Detail Bar -->
              <div class="chart-active-detail-strip mb-2.5 p-2 px-3 rounded-3 d-flex align-items-center justify-content-between flex-shrink-0" :class="activePoint ? 'active' : 'placeholder'">
                <div v-if="activePoint" class="d-flex align-items-center gap-2">
                  <i class="bi bi-calendar-event text-measure"></i>
                  <span class="fw-bold text-light small">{{ activePoint.formattedDate }} ({{ activePoint.weekday }})</span>
                  <span v-if="activePoint.isPeak" class="badge badge-peak ms-1">Pico</span>
                </div>
                <div v-else class="text-secondary small d-flex align-items-center gap-1.5">
                  <i class="bi bi-hand-index"></i>
                  <span>Toque numa barra para detalhes</span>
                </div>

                <div v-if="activePoint" class="d-flex align-items-baseline gap-3">
                  <div>
                    <span class="text-secondary small me-1">Energia:</span>
                    <span class="text-light fw-bold text-monospace">{{ activePoint.powerKwh !== null ? activePoint.powerKwh.toFixed(2) : '0.00' }}</span>
                    <span class="text-measure small ms-0.5">kWh</span>
                  </div>
                  <div v-if="activePoint.powerKwh !== null">
                    <span class="text-secondary small me-1">Custo:</span>
                    <span class="text-warning fw-bold text-monospace">{{ (activePoint.powerKwh * (energyPrice || 0.14)).toFixed(2) }}</span>
                    <span class="text-warning small ms-0.5">€</span>
                  </div>
                </div>
              </div>

              <!-- Highcharts Column Chart with Day and Value on Every Bar -->
              <div class="svg-chart-container flex-fill position-relative d-flex align-items-center justify-content-center overflow-hidden">
                <div ref="hcChart" class="hc-chart w-100"></div>
              </div>

            </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script>
import Highcharts from 'highcharts';

export default {
  name: 'PowerDetail',
  props: {
    type: { type: String, default: '' },
    server: { type: String, default: '192.168.0.2:1880' },
    data: { type: Object, required: true },
    title: { type: String, default: '' },
    titleIcon: { type: String, default: '' },
    warningThreshold: { type: Number, default: 0 },
    dangerThreshold: { type: Number, default: 0 },
    contractedPower: { type: Number, default: 0 },
    energyPrice: { type: Number, default: 0.14 },
    isMockActive: { type: Boolean, default: false }
  },
  emits: ['close'],
  data() {
    const now = new Date();
    return {
      sessions: [],
      loading: false,
      error: null,
      isUsingMockData: false,

      // Consumption Graph State
      graphData: [],
      graphLoading: false,
      graphError: null,
      selectedYear: now.getFullYear(),
      selectedMonth: now.getMonth(), // 0-11
      selectedPeriod: 'month', // default timeframe: 'today' | 'month' | 'year'
      hoveredDataIndex: null
    };
  },
  computed: {
    isCarSession() {
      return this.type === 'car1' || this.type === 'car2';
    },
    statusClass() {
      if (!this.contractedPower || !this.data || (this.data?.Power ?? 0) === 0) return '';
      
      const usagePercent = ((this.data?.Power ?? 0) / this.contractedPower) * 100;
      
      if (this.dangerThreshold > 0 && usagePercent >= this.dangerThreshold) {
        return 'text-danger';
      } else if (this.warningThreshold > 0 && usagePercent >= this.warningThreshold) {
        return 'text-warning';
      }
      
      return '';
    },
    monthTitle() {
      const d = new Date(this.selectedYear, this.selectedMonth, 1);
      const monthName = d.toLocaleDateString('pt-PT', { month: 'long' });
      return (monthName.charAt(0).toUpperCase() + monthName.slice(1)) + ' ' + this.selectedYear;
    },
    todayTitle() {
      const now = new Date();
      const day = String(now.getDate()).padStart(2, '0');
      const monthName = now.toLocaleDateString('pt-PT', { month: 'short' }).replace('.', '');
      const year = now.getFullYear();
      return `${day} ${monthName.charAt(0).toUpperCase() + monthName.slice(1)} ${year}`;
    },
    graphSubtitle() {
      if (this.selectedPeriod === 'today') return 'Consumo horário em quilowatt-hora (kWh)';
      if (this.selectedPeriod === 'year') return 'Consumo mensal em quilowatt-hora (kWh)';
      return 'Consumo diário em quilowatt-hora (kWh)';
    },
    sessionsSubtitle() {
      if (this.selectedPeriod === 'today') return 'Sessões registadas hoje';
      if (this.selectedPeriod === 'year') return 'Sessões registadas no ano';
      return 'Sessões registadas no mês';
    },
    kpiTotalLabel() {
      if (this.selectedPeriod === 'today') return 'Total Hoje';
      if (this.selectedPeriod === 'year') return 'Total Ano';
      return 'Total Mês';
    },
    kpiSessionsLabel() {
      if (this.selectedPeriod === 'today') return 'Sessões Hoje';
      if (this.selectedPeriod === 'year') return 'Sessões Ano';
      return 'Sessões Mês';
    },
    kpiCostLabel() {
      if (this.selectedPeriod === 'today') return 'Custo Hoje';
      if (this.selectedPeriod === 'year') return 'Custo Ano';
      return 'Custo Mês';
    },
    kpiPeakLabel() {
      if (this.selectedPeriod === 'today') return 'Pico Horário';
      if (this.selectedPeriod === 'year') return 'Pico Mensal';
      return 'Pico Diário';
    },
    sessionsTotalKwh() {
      if (!this.sessions || !Array.isArray(this.sessions)) return 0;
      return this.sessions.reduce((acc, sess) => acc + (Number(sess.energyKwh) || 0), 0);
    },
    sessionsTotalCost() {
      if (!this.sessions || !Array.isArray(this.sessions)) return 0;
      const rate = this.energyPrice || 0.15;
      return this.sessions.reduce((acc, sess) => {
        const cost = (sess.totalPrice !== undefined && sess.totalPrice !== null && sess.totalPrice > 0)
          ? Number(sess.totalPrice)
          : (Number(sess.energyKwh) || 0) * rate;
        return acc + cost;
      }, 0);
    },
    graphTotalKwh() {
      return this.graphData.reduce((acc, pt) => acc + (pt.powerKwh !== null ? pt.powerKwh : 0), 0);
    },
    graphTotalCost() {
      return this.graphTotalKwh * (this.energyPrice || 0.15);
    },
    graphValidDaysCount() {
      return this.graphData.filter(pt => pt.powerKwh !== null && pt.powerKwh > 0).length;
    },
    graphPeakDay() {
      let peak = null;
      for (const pt of this.graphData) {
        if (pt.powerKwh !== null && pt.powerKwh > 0 && (!peak || pt.powerKwh > peak.powerKwh)) {
          peak = pt;
        }
      }
      return peak;
    },
    graphMaxKwh() {
      let max = 0;
      this.graphData.forEach(pt => {
        if (pt.powerKwh !== null && pt.powerKwh > max) max = pt.powerKwh;
      });
      return max > 0 ? max : 5;
    },
    activePoint() {
      if (this.hoveredDataIndex !== null && this.chartPoints[this.hoveredDataIndex]) {
        return this.chartPoints[this.hoveredDataIndex];
      }
      return null;
    },
    chartPoints() {
      if (!this.graphData || this.graphData.length === 0) return [];

      return this.graphData.map((pt, index) => {
        let formattedVal = '0';
        if (pt.powerKwh !== null) {
          if (this.selectedPeriod === 'year') {
            formattedVal = pt.powerKwh >= 100 ? pt.powerKwh.toFixed(0) : pt.powerKwh.toFixed(1);
          } else {
            formattedVal = pt.powerKwh.toFixed(1);
          }
        }

        return {
          ...pt,
          index,
          formattedVal,
          isPeak: Boolean(this.graphPeakDay && this.graphPeakDay.id === pt.id && pt.powerKwh > 0)
        };
      });
    }
  },
  watch: {
    chartPoints() {
      this.scheduleChartRender();
    },
    graphLoading() {
      this.scheduleChartRender();
    },
    graphError() {
      this.scheduleChartRender();
    },
    type: {
      immediate: true,
      handler() {
        if (this.isCarSession) {
          this.fetchSessions();
        } else {
          this.fetchConsumptionGraph();
        }
      }
    },
    server() {
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    isMockActive: {
      immediate: true,
      handler(newVal) {
        if (newVal) {
          this.isUsingMockData = true;
          this.refreshData();
        }
      }
    }
  },
  methods: {
    refreshData() {
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    setPeriodType(period) {
      if (this.selectedPeriod === period) return;
      this.selectedPeriod = period;
      this.hoveredDataIndex = null;
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    prevMonth() {
      if (this.selectedMonth === 0) {
        this.selectedMonth = 11;
        this.selectedYear -= 1;
      } else {
        this.selectedMonth -= 1;
      }
      this.hoveredDataIndex = null;
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    nextMonth() {
      if (this.selectedMonth === 11) {
        this.selectedMonth = 0;
        this.selectedYear += 1;
      } else {
        this.selectedMonth += 1;
      }
      this.hoveredDataIndex = null;
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    prevYear() {
      this.selectedYear -= 1;
      this.hoveredDataIndex = null;
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    nextYear() {
      this.selectedYear += 1;
      this.hoveredDataIndex = null;
      if (this.isCarSession) {
        this.fetchSessions();
      } else {
        this.fetchConsumptionGraph();
      }
    },
    formatKpiTotal(val) {
      if (val >= 1000) return val.toFixed(0);
      return (val || 0).toFixed(1);
    },
    formatKpiPeak(val) {
      if (val >= 100) return val.toFixed(0);
      return (val || 0).toFixed(1);
    },
    formatIsoDate(d) {
      const year = d.getFullYear();
      const month = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${year}-${month}-${day}`;
    },
    getDateRange() {
      if (this.selectedPeriod === 'today') {
        const now = new Date();
        const start = new Date(now.getFullYear(), now.getMonth(), now.getDate());
        const end = new Date(now.getFullYear(), now.getMonth(), now.getDate() + 1);
        return {
          startDate: this.formatIsoDate(start),
          endDate: this.formatIsoDate(end)
        };
      }
      if (this.selectedPeriod === 'year') {
        const start = new Date(this.selectedYear, 0, 1);
        const end = new Date(this.selectedYear + 1, 0, 1);
        return {
          startDate: this.formatIsoDate(start),
          endDate: this.formatIsoDate(end)
        };
      }
      // Default: month
      const start = new Date(this.selectedYear, this.selectedMonth, 1);
      const end = new Date(this.selectedYear, this.selectedMonth + 1, 1);
      return {
        startDate: this.formatIsoDate(start),
        endDate: this.formatIsoDate(end)
      };
    },
    loadMockGraph() {
      this.graphLoading = true;
      this.graphError = null;
      this.hoveredDataIndex = null;
      this.isUsingMockData = true;

      const { startDate, endDate } = this.getDateRange();
      const mockResponse = this.generateMockGraphData(this.type || 'house', startDate, endDate);
      
      setTimeout(() => {
        this.graphData = this.parseGraphData(mockResponse);
        this.graphLoading = false;
      }, 200);
    },
    generateMockGraphData(measureType, startDateStr, endDateStr) {
      const dataset = [];
      const now = new Date();

      if (this.selectedPeriod === 'today') {
        const start = new Date(startDateStr);
        const currentHour = now.getHours();

        for (let h = 0; h < 24; h++) {
          const ptDate = new Date(start.getFullYear(), start.getMonth(), start.getDate(), h, 0, 0);
          const isFuture = ptDate.getDate() === now.getDate() && 
            ptDate.getMonth() === now.getMonth() && 
            ptDate.getFullYear() === now.getFullYear() && 
            h > currentHour;
          const isoString = ptDate.toISOString().replace('Z', '000Z');

          let kwh = null;
          if (!isFuture) {
            if (measureType === 'house') {
              let base = 0.35 + Math.sin(h * 0.28) * 0.15;
              if (h >= 7 && h <= 9) base += 0.85;
              if (h >= 12 && h <= 13) base += 0.45;
              if (h >= 19 && h <= 22) base += 1.35;
              kwh = Number(Math.max(0.2, base + (h % 3 === 0 ? 0.2 : 0)).toFixed(2));
            } else if (measureType === 'solar') {
              if (h >= 7 && h <= 19) {
                const solarFactor = Math.sin(((h - 7) / 12) * Math.PI);
                kwh = Number(Math.max(0.1, solarFactor * 3.6 + (h % 2 === 0 ? 0.25 : -0.1)).toFixed(2));
              } else {
                kwh = 0;
              }
            } else if (measureType === 'car1' || measureType === 'car2') {
              const isChargingHour = (h >= 1 && h <= 5);
              if (isChargingHour) {
                kwh = measureType === 'car1' ? 7.1 : 3.6;
              } else {
                kwh = 0;
              }
            } else {
              kwh = Number((0.4 + Math.sin(h * 0.3) * 0.25).toFixed(2));
            }
          }

          dataset.push([isoString, kwh]);
        }

        return {
          columns: [
            { name: 'timestamp', type: 'TIMESTAMP' },
            { name: 'power_kwh', type: 'DOUBLE' }
          ],
          dataset: dataset,
          count: dataset.length
        };
      }

      if (this.selectedPeriod === 'year') {
        const currentMonth = now.getMonth();
        const isCurrentYear = this.selectedYear === now.getFullYear();

        for (let m = 0; m < 12; m++) {
          const ptDate = new Date(this.selectedYear, m, 1);
          const isFuture = isCurrentYear && m > currentMonth;
          const isoString = ptDate.toISOString().replace('Z', '000Z');

          let kwh = null;
          if (!isFuture) {
            if (measureType === 'house') {
              const seasonFactor = (m <= 2 || m >= 10) ? 1.35 : (m >= 5 && m <= 7 ? 1.15 : 0.88);
              const base = 340 * seasonFactor + (m % 2 === 0 ? 18 : -12);
              kwh = Number(base.toFixed(1));
            } else if (measureType === 'solar') {
              const solarSeason = Math.sin((m / 11) * Math.PI);
              const base = 180 + solarSeason * 480 + (m % 3 === 0 ? 25 : -15);
              kwh = Number(base.toFixed(1));
            } else if (measureType === 'car1' || measureType === 'car2') {
              const base = measureType === 'car1' ? (240 + (m % 4) * 22) : (130 + (m % 3) * 15);
              kwh = Number(base.toFixed(1));
            } else {
              kwh = Number((280 + Math.sin(m) * 40).toFixed(1));
            }
          }

          dataset.push([isoString, kwh]);
        }

        return {
          columns: [
            { name: 'timestamp', type: 'TIMESTAMP' },
            { name: 'power_kwh', type: 'DOUBLE' }
          ],
          dataset: dataset,
          count: dataset.length
        };
      }

      // Month Mode (Days)
      const start = new Date(startDateStr);
      const end = new Date(endDateStr);
      let curr = new Date(start);
      let dayIndex = 0;

      while (curr < end) {
        const isoString = curr.toISOString().replace('Z', '000Z');
        const dayOfWeek = curr.getDay(); // 0 is Sun, 6 is Sat
        const isWeekend = dayOfWeek === 0 || dayOfWeek === 6;
        const isFuture = curr > now;

        let kwh = null;
        if (!isFuture) {
          if (measureType === 'house') {
            const base = isWeekend ? 16.2 : 13.5;
            const variance = Math.sin(dayIndex * 1.35) * 3.2 + Math.cos(dayIndex * 0.72) * 2.1;
            const peak = (dayIndex % 6 === 2 || dayIndex % 6 === 5) ? 4.5 : 0;
            kwh = Number(Math.max(4.8, base + variance + peak).toFixed(2));
          } else if (measureType === 'solar') {
            const weatherFactor = Math.sin(dayIndex * 0.9);
            const baseSolar = 23.5 + weatherFactor * 9.5;
            const noise = Math.cos(dayIndex * 2.2) * 2.8;
            kwh = Number(Math.max(3.5, baseSolar + noise).toFixed(2));
          } else if (measureType === 'car1' || measureType === 'car2') {
            const isChargeDay = (dayIndex % 3 === 0) || (isWeekend && dayIndex % 2 === 0);
            if (isChargeDay) {
              const chargeVal = measureType === 'car1' ? (22.5 + (dayIndex % 5) * 4.8) : (13.2 + (dayIndex % 4) * 3.5);
              kwh = Number(chargeVal.toFixed(2));
            } else {
              kwh = 0;
            }
          } else {
            kwh = Number((12 + Math.sin(dayIndex) * 4.5).toFixed(2));
          }
        }

        dataset.push([isoString, kwh]);
        curr.setDate(curr.getDate() + 1);
        dayIndex++;
      }

      return {
        columns: [
          { name: 'timestamp', type: 'TIMESTAMP' },
          { name: 'power_kwh', type: 'DOUBLE' }
        ],
        dataset: dataset,
        count: dataset.length
      };
    },
    fetchConsumptionGraph() {
      if (this.isCarSession) return;
      this.graphLoading = true;
      this.graphError = null;
      this.hoveredDataIndex = null;

      if (this.isMockActive || this.isUsingMockData) {
        this.loadMockGraph();
        return;
      }

      let serverHost = this.server || '192.168.0.2:1880';
      if (!serverHost.startsWith('http://') && !serverHost.startsWith('https://')) {
        serverHost = 'http://' + serverHost;
      }

      const { startDate, endDate } = this.getDateRange();
      const measureType = this.type || 'house';
      const url = `${serverHost}/consumptionGraph/${measureType}?startDate=${encodeURIComponent(startDate)}&endDate=${encodeURIComponent(endDate)}`;

      fetch(url)
        .then(response => {
          if (!response.ok) {
            throw new Error(`Erro na resposta do servidor (${response.status})`);
          }
          return response.json();
        })
        .then(data => {
          this.isUsingMockData = false;
          this.graphData = this.parseGraphData(data);
          this.graphLoading = false;
        })
        .catch(error => {
          console.error('Error fetching consumption graph for ' + measureType + ':', error);
          this.graphError = 'Não foi possível carregar os dados de consumo.';
          this.graphLoading = false;
        });
    },
    parseGraphData(response) {
      if (!response || !Array.isArray(response.dataset)) return [];

      const colIndex = {};
      if (Array.isArray(response.columns)) {
        response.columns.forEach((col, idx) => {
          if (col && col.name) colIndex[col.name] = idx;
        });
      }

      const timeIdx = colIndex['timestamp'] !== undefined ? colIndex['timestamp'] : 0;
      const kwhIdx = colIndex['power_kwh'] !== undefined ? colIndex['power_kwh'] : 1;

      return response.dataset.map((row, index) => {
        if (!Array.isArray(row)) return null;
        const rawTime = row[timeIdx];
        const rawKwh = row[kwhIdx];

        let dateObj = null;
        if (rawTime) {
          dateObj = new Date(rawTime);
          if (isNaN(dateObj.getTime())) {
            const clean = String(rawTime).replace(/(\.\d{3})\d+/, '$1');
            dateObj = new Date(clean);
          }
        }

        const hasValue = rawKwh !== null && rawKwh !== undefined && !isNaN(Number(rawKwh));
        const kwhValue = hasValue ? Math.max(0, Number(rawKwh)) : null;

        let dayNum = `${index + 1}`;
        let weekday = '';
        let formattedDate = rawTime || `Ponto ${index + 1}`;
        let formattedShortDate = `Ponto ${index + 1}`;

        if (this.selectedPeriod === 'today') {
          const hour = dateObj && !isNaN(dateObj.getTime()) ? dateObj.getHours() : index;
          const hourStr = String(hour).padStart(2, '0');
          dayNum = `${hourStr}h`;
          weekday = 'Hoje';
          formattedDate = `Hoje, ${hourStr}:00`;
          formattedShortDate = `${hourStr}:00`;
        } else if (this.selectedPeriod === 'year') {
          const monthNameShort = dateObj && !isNaN(dateObj.getTime()) 
            ? dateObj.toLocaleDateString('pt-PT', { month: 'short' }) 
            : `Mês ${index + 1}`;
          const monthNameLong = dateObj && !isNaN(dateObj.getTime()) 
            ? dateObj.toLocaleDateString('pt-PT', { month: 'long' }) 
            : `Mês ${index + 1}`;
          const yearVal = dateObj && !isNaN(dateObj.getTime()) ? dateObj.getFullYear() : this.selectedYear;
          dayNum = monthNameShort.charAt(0).toUpperCase() + monthNameShort.slice(1).replace('.', '');
          weekday = `${yearVal}`;
          formattedDate = `${monthNameLong.charAt(0).toUpperCase() + monthNameLong.slice(1)} ${yearVal}`;
          formattedShortDate = `${dayNum} ${yearVal}`;
        } else {
          // Month
          const d = dateObj && !isNaN(dateObj.getTime()) ? dateObj.getDate() : index + 1;
          dayNum = `${d}`;
          weekday = dateObj && !isNaN(dateObj.getTime()) ? dateObj.toLocaleDateString('pt-PT', { weekday: 'short' }) : '';
          formattedDate = dateObj && !isNaN(dateObj.getTime()) ? dateObj.toLocaleDateString('pt-PT', { day: '2-digit', month: '2-digit', year: 'numeric' }) : (rawTime || `Dia ${d}`);
          formattedShortDate = dateObj && !isNaN(dateObj.getTime()) ? `${d} ${dateObj.toLocaleDateString('pt-PT', { month: 'short' })}` : `Dia ${d}`;
        }

        return {
          id: `pt-${index}`,
          timestamp: rawTime,
          date: dateObj,
          dayNumber: dayNum,
          weekday: weekday,
          formattedDate: formattedDate,
          formattedShortDate: formattedShortDate,
          powerKwh: kwhValue,
          displayKwh: kwhValue !== null ? kwhValue : 0
        };
      }).filter(item => item !== null);
    },
    scheduleChartRender() {
      if (this._hcPending) return;
      this._hcPending = true;
      this.$nextTick(() => {
        this._hcPending = false;
        this.renderChart();
      });
    },
    destroyChart() {
      if (this._hcChart) {
        this._hcChart.destroy();
        this._hcChart = null;
      }
    },
    renderChart() {
      this.destroyChart();
      const el = this.$refs.hcChart;
      if (!el || this.graphLoading || this.graphError || this.chartPoints.length === 0) return;
      this._hcRgb = this.getThemeRgb(el);
      this._hcActiveIndex = null;
      this._hcChart = Highcharts.chart(el, this.buildChartOptions(el));
      this.applyChartHighlight();
    },
    getThemeRgb(el) {
      let rgb = '';
      if (el && typeof window !== 'undefined') {
        rgb = window.getComputedStyle(el).getPropertyValue('--measure-color-rgb').trim();
      }
      return rgb || '56, 189, 248';
    },
    chartGradient(rgb, kind) {
      const c = (a) => `rgba(${rgb}, ${a})`;
      let stops;
      if (kind === 'active') {
        stops = [[0, 'rgba(255, 255, 255, 0.95)'], [0.4, c(0.95)], [1, c(0.5)]];
      } else if (kind === 'peak') {
        stops = [[0, 'rgba(253, 224, 71, 0.95)'], [0.6, c(0.85)], [1, c(0.3)]];
      } else {
        stops = [[0, c(0.95)], [0.65, c(0.75)], [1, c(0.25)]];
      }
      return { linearGradient: { x1: 0, y1: 0, x2: 0, y2: 1 }, stops };
    },
    applyChartHighlight() {
      const chart = this._hcChart;
      if (!chart || !chart.series[0]) return;
      const idx = this.hoveredDataIndex;
      const prev = this._hcActiveIndex;
      if (idx === prev) return;
      this._hcActiveIndex = idx;
      const activeFill = this.chartGradient(this._hcRgb, 'active');
      const allPoints = chart.series[0].points;
      // Entering or leaving the highlight dims/restores every bar; moving between bars only touches two
      const changed = idx === null || prev === null ? allPoints : [allPoints[prev], allPoints[idx]].filter(Boolean);
      changed.forEach(p => {
        const active = idx === p.index;
        if (p.graphic) {
          p.graphic.attr({
            opacity: idx !== null && !active ? 0.45 : 1,
            fill: active ? activeFill : p.color
          });
        }
        // A class toggle avoids dataLabel.css(), which rebuilds the SVG text on every pointer move
        p.dataLabel?.element.classList.toggle('hc-label-active', active);
      });
    },
    buildChartOptions(el) {
      const vm = this;
      const pts = this.chartPoints;
      const count = pts.length;
      const rgb = this.getThemeRgb(el);
      const maxVal = Math.max(1, this.graphMaxKwh) * 1.18;
      const tickPositions = [0, 1, 2, 3, 4].map(i => (maxVal * i) / 4);
      const valueFont = count <= 15 ? '10px' : (count <= 31 ? '8.5px' : '7.5px');
      const dayFont = count <= 15 ? '11px' : (count <= 31 ? '9.5px' : '8px');
      const maxBarWidth = count <= 12 ? 38 : (count <= 24 ? 22 : 18);
      const normalFill = this.chartGradient(rgb, 'normal');
      const peakFill = this.chartGradient(rgb, 'peak');

      const seriesData = pts.map(pt => ({
        y: pt.powerKwh !== null ? pt.powerKwh : 0,
        color: pt.isPeak ? peakFill : normalFill,
        dataLabels: pt.isPeak ? { className: 'hc-label-peak' } : undefined
      }));

      return {
        chart: {
          type: 'column',
          backgroundColor: 'transparent',
          animation: false,
          spacing: [18, 6, 4, 0],
          style: { fontFamily: 'monospace' }
        },
        title: { text: null },
        credits: { enabled: false },
        legend: { enabled: false },
        accessibility: { enabled: false },
        exporting: { enabled: false },
        tooltip: {
          shared: true,
          animation: false,
          formatter() {
            if (this.points && this.points[0]) {
              const idx = this.points[0].point.index;
              if (vm.hoveredDataIndex !== idx) {
                vm.hoveredDataIndex = idx;
                vm.applyChartHighlight();
              }
            }
            return false;
          }
        },
        xAxis: {
          categories: pts.map(pt => pt.dayNumber),
          lineColor: 'rgba(255, 255, 255, 0.22)',
          lineWidth: 1.5,
          tickLength: 0,
          crosshair: { width: 1.5, color: 'rgba(255, 255, 255, 0.35)', dashStyle: 'ShortDot' },
          labels: {
            useHTML: true,
            y: 18,
            style: { color: '#94a3b8', fontSize: dayFont, fontFamily: 'monospace', fontWeight: '500' },
            formatter() {
              const p = pts[this.pos];
              if (p && p.isPeak) {
                return `<span style="color:#fde047;font-weight:bold">${this.value}</span>`;
              }
              return this.value;
            }
          }
        },
        yAxis: {
          title: { text: null },
          min: 0,
          max: maxVal,
          tickPositions,
          gridLineWidth: 1,
          gridLineColor: 'rgba(255, 255, 255, 0.06)',
          gridLineDashStyle: 'Dash',
          lineWidth: 0,
          labels: {
            x: -6,
            style: { color: '#94a3b8', fontSize: '10px', fontFamily: 'monospace' },
            formatter() {
              return this.value >= 10 ? this.value.toFixed(0) : this.value.toFixed(1);
            }
          }
        },
        plotOptions: {
          series: {
            animation: false,
            stickyTracking: true,
            states: { hover: { enabled: false }, inactive: { enabled: false } },
            point: {
              events: {
                mouseOver() {
                  if (vm.hoveredDataIndex !== this.index) {
                    vm.hoveredDataIndex = this.index;
                    vm.applyChartHighlight();
                  }
                },
                click() {
                  vm.hoveredDataIndex = this.index;
                  vm.applyChartHighlight();
                }
              }
            }
          },
          column: {
            borderWidth: 0,
            borderRadius: 3,
            groupPadding: 0,
            pointPadding: 0.14,
            maxPointWidth: maxBarWidth,
            dataLabels: {
              enabled: true,
              crop: false,
              overflow: 'allow',
              allowOverlap: true,
              y: -2,
              style: {
                color: 'rgba(226, 232, 240, 0.88)',
                fontSize: valueFont,
                fontWeight: '600',
                textOutline: 'none',
                fontFamily: 'system-ui, -apple-system, monospace'
              },
              formatter() {
                if (!(this.y > 0)) return null;
                const p = pts[this.point.index];
                return p ? p.formattedVal : null;
              }
            }
          }
        },
        series: [{
          name: 'kWh',
          data: seriesData
        }]
      };
    },
    loadMockSessions() {
      this.loading = true;
      this.error = null;
      this.isUsingMockData = true;

      const { startDate, endDate } = this.getDateRange();
      const mockResponse = this.generateMockSessions(this.type || 'car1', startDate, endDate);
      setTimeout(() => {
        this.sessions = this.parseSessions(mockResponse);
        this.loading = false;
      }, 200);
    },
    generateMockSessions(carType, startDateStr, endDateStr) {
      const now = new Date();
      const dataset = [];
      const rate = this.energyPrice || 0.15;
      const isCar1 = carType === 'car1';
      const maxPower = isCar1 ? 7400 : 3700;

      const { startDate, endDate } = (startDateStr && endDateStr) ? { startDate: startDateStr, endDate: endDateStr } : this.getDateRange();
      const startRange = new Date(startDate);
      const endRange = new Date(endDate);

      // 1. Live Active Session if vehicle is currently drawing power or mock active
      const currentPower = (this.data && this.data.Power) ? this.data.Power : 0;
      if ((currentPower > 0 || this.isMockActive) && now >= startRange && now < endRange) {
        const liveStartTime = new Date(now.getTime() - 5400000); // started 1.5h ago
        const liveKwh = isCar1 ? Math.max(1.8, Number(((this.data?.Today || 14.8)).toFixed(2))) : Math.max(1.2, Number(((this.data?.Today || 7.4)).toFixed(2)));
        const livePrice = Number((liveKwh * rate).toFixed(2));

        dataset.push([
          liveStartTime.toISOString().replace('Z', '000Z'),
          `sess-mock-live-${carType}`,
          'zine-tenant-1',
          carType,
          liveStartTime.toISOString().replace('Z', '000Z'),
          null, // active session
          5400, // 1h 30m
          Math.round(liveKwh * 1000),
          liveKwh,
          currentPower > 0 ? currentPower : maxPower,
          livePrice
        ]);
      }

      // 2. Realistic completed sessions tailored to selected period
      if (this.selectedPeriod === 'today') {
        const sTime = new Date(startRange.getFullYear(), startRange.getMonth(), startRange.getDate(), 8, 30, 0);
        if (sTime < now) {
          const durationMin = 135;
          const eTime = new Date(sTime.getTime() + durationMin * 60000);
          const kwh = isCar1 ? 16.2 : 8.1;
          const price = Number((kwh * rate).toFixed(2));
          dataset.push([
            sTime.toISOString().replace('Z', '000Z'),
            `sess-mock-${carType}-today-1`,
            'zine-tenant-1',
            carType,
            sTime.toISOString().replace('Z', '000Z'),
            eTime.toISOString().replace('Z', '000Z'),
            durationMin * 60,
            Math.round(kwh * 1000),
            kwh,
            maxPower,
            price
          ]);
        }
      } else if (this.selectedPeriod === 'year') {
        const currentMonth = now.getMonth();
        const isCurrentYear = this.selectedYear === now.getFullYear();
        const maxMonth = isCurrentYear ? currentMonth : 11;

        for (let m = 0; m <= maxMonth; m++) {
          const daysInMonth = [4, 12, 20, 26];
          daysInMonth.forEach((d, idx) => {
            const sTime = new Date(this.selectedYear, m, d, 21, 0, 0);
            if (sTime <= now) {
              const durationMin = 240 + (idx * 30);
              const eTime = new Date(sTime.getTime() + durationMin * 60000);
              const kwh = isCar1 ? Number((28 + idx * 4.5).toFixed(1)) : Number((14 + idx * 2.2).toFixed(1));
              const price = Number((kwh * rate).toFixed(2));
              dataset.push([
                sTime.toISOString().replace('Z', '000Z'),
                `sess-mock-${carType}-${this.selectedYear}-${m + 1}-${d}`,
                'zine-tenant-1',
                carType,
                sTime.toISOString().replace('Z', '000Z'),
                eTime.toISOString().replace('Z', '000Z'),
                durationMin * 60,
                Math.round(kwh * 1000),
                kwh,
                maxPower,
                price
              ]);
            }
          });
        }
      } else {
        // Month mode
        const daysInSelectedMonth = new Date(this.selectedYear, this.selectedMonth + 1, 0).getDate();
        const sampleDays = [2, 5, 9, 13, 17, 21, 25, 28].filter(d => d <= daysInSelectedMonth);
        sampleDays.forEach((d, idx) => {
          const sTime = new Date(this.selectedYear, this.selectedMonth, d, 21, 15, 0);
          if (sTime <= now) {
            const durationMin = 210 + ((idx % 4) * 45);
            const eTime = new Date(sTime.getTime() + durationMin * 60000);
            const kwh = isCar1 ? Number((26 + (idx % 5) * 5.2).toFixed(1)) : Number((13 + (idx % 5) * 2.6).toFixed(1));
            const price = Number((kwh * rate).toFixed(2));
            dataset.push([
              sTime.toISOString().replace('Z', '000Z'),
              `sess-mock-${carType}-${this.selectedMonth + 1}-${d}`,
              'zine-tenant-1',
              carType,
              sTime.toISOString().replace('Z', '000Z'),
              eTime.toISOString().replace('Z', '000Z'),
              durationMin * 60,
              Math.round(kwh * 1000),
              kwh,
              maxPower,
              price
            ]);
          }
        });
      }

      dataset.sort((a, b) => new Date(b[4]).getTime() - new Date(a[4]).getTime());

      return {
        columns: [
          { name: 'timestamp', type: 'TIMESTAMP' },
          { name: 'session_id', type: 'STRING' },
          { name: 'tenant_id', type: 'STRING' },
          { name: 'measure_type', type: 'STRING' },
          { name: 'start_time', type: 'TIMESTAMP' },
          { name: 'end_time', type: 'TIMESTAMP' },
          { name: 'duration_seconds', type: 'INT' },
          { name: 'energy_wh', type: 'INT' },
          { name: 'energy_kwh', type: 'DOUBLE' },
          { name: 'max_watts', type: 'INT' },
          { name: 'total_price', type: 'DOUBLE' }
        ],
        dataset: dataset,
        count: dataset.length
      };
    },
    fetchSessions() {
      if (!this.isCarSession) return;
      this.loading = true;
      this.error = null;

      if (this.isMockActive || this.isUsingMockData) {
        this.loadMockSessions();
        return;
      }

      let serverHost = this.server || '192.168.0.2:1880';
      if (!serverHost.startsWith('http://') && !serverHost.startsWith('https://')) {
        serverHost = 'http://' + serverHost;
      }
      const { startDate, endDate } = this.getDateRange();
      const url = `${serverHost}/chargeSessions/${this.type}?startDate=${encodeURIComponent(startDate)}&endDate=${encodeURIComponent(endDate)}`;

      fetch(url)
        .then(response => {
          if (!response.ok) {
            throw new Error(`Erro na resposta do servidor (${response.status})`);
          }
          return response.json();
        })
        .then(data => {
          this.isUsingMockData = false;
          this.sessions = this.parseSessions(data);
          this.loading = false;
        })
        .catch(error => {
          console.error('Error fetching charge sessions for ' + this.type + ':', error);
          this.error = 'Não foi possível carregar o histórico de sessões.';
          this.loading = false;
        });
    },
    parseSessions(response) {
      if (!response || !Array.isArray(response.dataset)) return [];

      const colIndex = {};
      if (Array.isArray(response.columns)) {
        response.columns.forEach((col, idx) => {
          if (col && col.name) colIndex[col.name] = idx;
        });
      }

      return response.dataset.map((row, rIdx) => {
        if (!Array.isArray(row)) return row;

        const getVal = (name, fallbackIdx) => {
          const idx = colIndex[name] !== undefined ? colIndex[name] : fallbackIdx;
          return idx !== undefined && idx < row.length ? row[idx] : null;
        };

        const rawEnergyKwh = getVal('energy_kwh', 8);
        const rawKwh = getVal('kwh', 12);
        const resolvedEnergyKwh = rawEnergyKwh !== null && rawEnergyKwh !== undefined ? Number(rawEnergyKwh) : (rawKwh !== null && rawKwh !== undefined ? Number(rawKwh) : 0);

        return {
          id: getVal('session_id', 1) || `session-${rIdx}`,
          timestamp: getVal('timestamp', 0),
          tenantId: getVal('tenant_id', 2),
          measureType: getVal('measure_type', 3) || getVal('measureType', 11),
          startTime: getVal('start_time', 4) || getVal('timestamp', 0),
          endTime: getVal('end_time', 5),
          durationSeconds: Number(getVal('duration_seconds', 6)) || 0,
          energyWh: Number(getVal('energy_wh', 7)) || 0,
          energyKwh: isNaN(resolvedEnergyKwh) ? 0 : resolvedEnergyKwh,
          maxWatts: Number(getVal('max_watts', 9)) || 0,
          totalPrice: Number(getVal('total_price', 10)) || 0
        };
      });
    },
    formatDate(val) {
      if (!val) return '-';
      try {
        let d = new Date(val);
        if (isNaN(d.getTime())) {
          const cleanVal = String(val).replace(/(\.\d{3})\d+/, '$1');
          d = new Date(cleanVal);
        }
        if (isNaN(d.getTime())) return val;
        return d.toLocaleDateString('pt-PT', { day: '2-digit', month: '2-digit', year: 'numeric' });
      } catch (e) {
        return val;
      }
    },
    formatTime(val) {
      if (!val) return '-';
      try {
        let d = new Date(val);
        if (isNaN(d.getTime())) {
          const cleanVal = String(val).replace(/(\.\d{3})\d+/, '$1');
          d = new Date(cleanVal);
        }
        if (isNaN(d.getTime())) return val;
        return d.toLocaleTimeString('pt-PT', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      } catch (e) {
        return val;
      }
    },
    formatDuration(sec) {
      if (sec == null || isNaN(sec) || sec <= 0) return '0s';
      const totalSeconds = Math.round(sec);
      const hours = Math.floor(totalSeconds / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;

      if (hours > 0) {
        return `${hours}h ${minutes}m ${seconds}s`;
      }
      if (minutes > 0) {
        return `${minutes}m ${seconds}s`;
      }
      return `${sec < 10 && sec > 0 ? sec.toFixed(1) : seconds}s`;
    }
  },
  mounted() {
    console.log("PowerDetail mounted for:", this.title, "type:", this.type);
    this.scheduleChartRender();
  },
  beforeUnmount() {
    this.destroyChart();
  }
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

.power-detail-container {
  --measure-color: #38bdf8;
  --measure-color-rgb: 56, 189, 248;
}

/* Header Section: Navigation Bar & Hero KPIs */
.header-section {
  flex-shrink: 0;
}

.header-nav-bar {
  min-height: 2.75rem;
  flex-wrap: nowrap;
}

.title-block {
  min-width: 0;
}

.title-text-block {
  min-width: 0;
}

/* Compact single-strip KPIs inside the top bar (one flat container, divider-separated) */
.header-kpis-grid {
  display: flex;
  flex-wrap: nowrap;
  align-items: stretch;
  flex: 0 1 auto;
  min-width: 0;
  margin-left: auto;
  overflow: hidden;
  background: #0f172a;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 0.65rem;
}

.kpi-hero-card {
  background: transparent;
  border: 0;
  border-radius: 0;
  padding: 0.3rem 0.85rem;
  height: 2.5rem;
  min-width: 0;
  flex: 0 1 auto;
}

.kpi-hero-card + .kpi-hero-card {
  border-left: 1px solid rgba(255, 255, 255, 0.08);
}


.kpi-hero-content {
  min-width: 0;
}

.kpi-hero-label {
  font-size: 0.62rem;
  letter-spacing: 0.05em;
  line-height: 1;
  margin-bottom: 0.15rem;
}

.kpi-hero-val {
  font-size: 1.1rem;
  line-height: 1.1;
  letter-spacing: -0.01em;
}

.kpi-hero-unit {
  font-size: 0.75rem;
  line-height: 1.1;
}

.kpi-hero-sub {
  font-size: 0.7rem;
  line-height: 1.1;
}

.kpi-hero-loading {
  font-size: 1.1rem;
  font-weight: 700;
  color: #94a3b8;
}

.text-measure {
  color: var(--measure-color, #38bdf8) !important;
}

.title-icon {
  color: var(--measure-color, #38bdf8);
  font-size: 1.6rem;
  line-height: 1;
  padding: 0 0.15rem 0 0.35rem;
  border-left: 2px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.5);
  margin-left: 0.25rem;
}

.page-eyebrow {
  color: #94a3b8;
  font-size: 0.66rem;
  letter-spacing: 0.1em;
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.2rem;
  white-space: nowrap;
}

.btn-refresh-sm {
  width: 2.5rem;
  height: 2.5rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  flex-shrink: 0;
  color: var(--measure-color, #38bdf8);
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.08);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
  border-radius: 0.65rem;
  font-size: 1rem;
  line-height: 1;
}

.section-icon-avatar {
  width: 1.85rem;
  height: 1.85rem;
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.1);
  color: var(--measure-color, #38bdf8);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.2);
  font-size: 0.95rem;
}

.page-title {
  color: #f8fafc;
  font-size: 1.35rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.2;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}


.section-title {
  color: #f8fafc;
  font-size: 1.15rem;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.btn-back {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.12);
  color: #cbd5e1;
  height: 2.5rem;
  padding: 0 1.15rem;
  border-radius: 0.75rem;
  font-weight: 600;
  font-size: 0.925rem;
  letter-spacing: -0.01em;
  flex-shrink: 0;
  white-space: nowrap;
}

.btn-back .back-icon {
  color: var(--measure-color, #38bdf8);
  font-size: 1.05rem;
}

.btn-measure {
  color: var(--measure-color, #38bdf8);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.08);
  font-weight: 600;
  border-radius: 0.75rem;
  height: 2.5rem;
  padding: 0 1.15rem;
  font-size: 0.925rem;
  letter-spacing: -0.01em;
  flex-shrink: 0;
  white-space: nowrap;
}

.btn-measure-outline {
  color: var(--measure-color, #38bdf8);
  border: 1px dashed rgba(var(--measure-color-rgb, 56, 189, 248), 0.5);
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.06);
  font-weight: 600;
  border-radius: 0.75rem;
  padding: 0.45rem 1rem;
  font-size: 0.875rem;
}

.badge-mock-indicator {
  background: rgba(251, 191, 36, 0.12);
  border: 1px solid rgba(251, 191, 36, 0.35);
  color: #fbbf24;
  height: 2.5rem;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  flex-shrink: 0;
  white-space: nowrap;
}

.power-detail-container .lucien-card {
  background: linear-gradient(180deg, #131b38 0%, #090e24 100%);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.3);
}

.badge-sessions {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.15);
  color: var(--measure-color, #38bdf8);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.3);
  font-weight: 600;
  padding: 0.35rem 0.65rem;
  border-radius: 0.5rem;
}

.alert-measure {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.08);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.2);
  color: var(--measure-color, #38bdf8);
}

.bg-navy-card {
  background: #151e41 !important;
}

.bg-dark-navy {
  background-color: #0b1333 !important;
}

.text-info {
  color: #5c9cff !important;
}

.text-warning-status {
  color: #ffda6a !important;
}

.text-danger-status {
  color: #dc3545 !important;
}

.status-transition {
  transition: color 0.5s ease;
}

.text-warning {
  color: #ffda6a !important;
}

.text-monospace {
  font-family: "Chivo Mono Variable", monospace;
  font-weight: 600;
}

/* Sessions Scrollable Container */
.sessions-scroll-container {
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.2) transparent;
}

.sessions-scroll-container::-webkit-scrollbar {
  width: 6px;
}

.sessions-scroll-container::-webkit-scrollbar-track {
  background: transparent;
}

.sessions-scroll-container::-webkit-scrollbar-thumb {
  background-color: rgba(255, 255, 255, 0.18);
  border-radius: 6px;
}

/* Header row for desktop view (table-like structure) */
.session-row-header {
  grid-template-columns: minmax(220px, 2fr) minmax(140px, 1.2fr) minmax(130px, 1fr) minmax(120px, 1fr) minmax(110px, 0.9fr);
  column-gap: 1.25rem;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  padding-bottom: 0.35rem;
}

/* Row-style Card */
.session-row-card {
  background: linear-gradient(145deg, #141c3d 0%, #0c1228 100%);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 0.85rem;
  padding: 0.85rem 1.25rem;
  display: grid;
  grid-template-columns: minmax(220px, 2fr) minmax(140px, 1.2fr) minmax(130px, 1fr) minmax(120px, 1fr) minmax(110px, 0.9fr);
  align-items: center;
  column-gap: 1.25rem;
}

/* Avatar / Status Icon */
.session-status-avatar {
  width: 2.35rem;
  height: 2.35rem;
  font-size: 1.15rem;
  flex-shrink: 0;
}

.avatar-completed {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.12);
  color: var(--measure-color, #38bdf8);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.25);
}

.avatar-charging {
  background: rgba(52, 211, 153, 0.2);
  color: #34d399;
  border: 1px solid rgba(52, 211, 153, 0.4);
}

/* Date Typography */
.session-date-text {
  font-size: 0.95rem;
  letter-spacing: -0.01em;
  line-height: 1.2;
}

/* Badges */
.badge-charging-active {
  background: rgba(52, 211, 153, 0.15);
  color: #34d399;
  border: 1px solid rgba(52, 211, 153, 0.35);
  font-size: 0.78rem;
  font-weight: 700;
  padding: 0.35rem 0.65rem;
  border-radius: 50rem;
}

.active-pulse-dot {
  width: 0.45rem;
  height: 0.45rem;
  background-color: #34d399;
  border-radius: 50%;
}

.badge-duration-pill {
  background: rgba(255, 255, 255, 0.06);
  color: #cbd5e1;
  border: 1px solid rgba(255, 255, 255, 0.12);
  font-size: 0.78rem;
  font-weight: 600;
  padding: 0.35rem 0.65rem;
  border-radius: 50rem;
}

/* Metric values */
.val-primary {
  font-size: 1.15rem;
  font-weight: 700;
  line-height: 1.2;
}

.val-cost-primary {
  font-size: 1.45rem !important;
  font-weight: 800 !important;
  letter-spacing: -0.02em;
  color: white;
  background: linear-gradient(180deg, #ffffff 0%, #ffffff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.val-unit {
  font-size: 0.8rem;
  font-weight: 600;
}

.val-cost-unit {
  font-size: 0.95rem !important;
  font-weight: 800 !important;
  color: #f59e0b !important;
}

.fs-cost-hero {
  font-size: 2.35rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: white;
  background: linear-gradient(180deg, #ffffff 0%, #ffffff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.fs-cost-unit {
  font-size: 1.25rem;
  font-weight: 800;
  color: #f59e0b;
}

/* Empty State Circle */
.empty-icon-circle {
  width: 4.5rem;
  height: 4.5rem;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* Consumption Chart Header Toolbar & 3-Zone Proportional Layout */
.chart-header-toolbar {
  min-height: 4rem;
  background: rgba(15, 23, 42, 0.4);
}

.chart-header-grid {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  width: 100%;
  flex-wrap: wrap;
}

.header-zone-left {
  justify-self: start;
}

.header-zone-center {
  justify-self: end;
  margin-left: auto;
}

/* Period Filter Buttons Group (Left Zone) */
.period-filter-group {
  height: 2.5rem;
  display: inline-flex;
  align-items: stretch;
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 0.65rem;
  padding: 0.2rem;
}

.btn-period-tab {
  background: transparent;
  border: 1px solid transparent;
  color: #94a3b8;
  font-weight: 600;
  padding: 0 0.85rem;
  font-size: 0.8rem;
  border-radius: 0.45rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.btn-period-tab.active {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.22);
  color: var(--measure-color, #38bdf8);
  border: 1px solid var(--measure-color, #38bdf8);
  font-weight: 700;
}

/* Specific Month / Year / Date Navigation Stepper (Center Zone) */
.period-stepper-control {
  height: 2.5rem;
  display: inline-flex;
  align-items: center;
  background: linear-gradient(135deg, rgba(15, 23, 42, 0.8) 0%, rgba(30, 41, 59, 0.5) 100%);
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 0.65rem;
  padding: 0.2rem 0.35rem;
}

.stepper-label {
  font-size: 0.85rem;
  letter-spacing: 0.01em;
  font-weight: 700;
  min-width: 6.5rem;
  text-align: center;
}

.btn-stepper {
  width: 2.1rem;
  height: 2.1rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: 1px solid transparent;
  color: #94a3b8;
  border-radius: 0.45rem;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  line-height: 1;
  font-size: 0.85rem;
}


/* Interactive Floating Detail Bar */
.chart-active-detail-strip {
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(255, 255, 255, 0.08);
  min-height: 2.5rem;
}

.chart-active-detail-strip.active {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.08);
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
}

.badge-peak {
  background: rgba(250, 204, 21, 0.15);
  color: #facc15;
  border: 1px solid rgba(250, 204, 21, 0.3);
  font-size: 0.68rem;
  font-weight: 700;
  text-transform: uppercase;
  padding: 0.2rem 0.45rem;
}

/* Data label states (the active rule comes last so it wins over the peak one) */
.hc-chart :deep(.hc-label-peak text) {
  fill: #fde047 !important;
  font-weight: bold !important;
}

.hc-chart :deep(.hc-label-active text) {
  fill: #ffffff !important;
  font-weight: bold !important;
}

/* Highcharts Chart Container */
.svg-chart-container {
  min-height: 220px;
  max-height: 400px;
}

.hc-chart {
  height: 300px;
  max-height: 400px;
  cursor: pointer;
  user-select: none;
}

.spin {
  animation: spin 1s linear infinite;
  display: inline-block;
}

@keyframes spin {
  100% {
    transform: rotate(360deg);
  }
}
</style>
