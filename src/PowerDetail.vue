<template>
  <div class="flex-fill d-flex flex-column p-3 p-md-4 overflow-hidden power-detail-container" :class="'measure-' + (type || 'house')">
    <div class="mb-3 mb-md-4 header-container">
      <div class="header-left d-flex align-items-center">
        <button type="button" class="btn btn-back d-flex align-items-center gap-2" @click="$emit('close')">
          <i class="bi bi-arrow-left back-icon"></i> <span>Voltar</span>
        </button>
      </div>

      <div class="header-center d-flex align-items-center justify-content-center gap-2.5">
        <div class="icon-avatar d-flex align-items-center justify-content-center rounded-3 flex-shrink-0">
          <i class="bi" :class="titleIcon"/>
        </div>
        <div class="mx-3 text-start">
          <h2 class="mb-0 page-title fw-bold text-light">{{ title }}</h2>
          <span class="page-subtitle text-uppercase">{{ isCarSession ? 'Histórico de Carregamento' : 'Histórico de Consumo' }}</span>
        </div>
      </div>

      <div class="header-right d-flex align-items-center justify-content-end gap-2">
        <span v-if="isUsingMockData || isMockActive" class="badge badge-mock-indicator d-inline-flex align-items-center gap-1.5 px-2.5 py-1.5 rounded-pill" title="A apresentar dados simulados">
          <i class="bi bi-stars text-warning"></i>
          <span class="d-none d-sm-inline">Mock</span>
        </span>
        <button type="button" class="btn btn-measure btn-sm px-3 d-flex align-items-center gap-2 rounded-3" @click="refreshData" :disabled="loading || graphLoading">
          <i class="bi bi-arrow-clockwise" :class="(loading || graphLoading) ? 'spin' : ''"></i> <span>Atualizar</span>
        </button>
      </div>
    </div>

    <!-- CAR1 / CAR2 VIEW (Charging Sessions History - Row Cards Table-Style) -->
    <div v-if="isCarSession" class="flex-fill d-flex flex-column overflow-hidden car-view-container">
      
      <!-- Sessions Cards Column (Full width & scrollable) -->
      <div class="flex-fill overflow-hidden d-flex flex-column">
        <div class="lucien-card flex-fill overflow-hidden d-flex flex-column">
          <div class="lucien-card-inner d-flex flex-column p-0 flex-fill overflow-hidden">
            
            <!-- Header Bar with Period Filter & Date Stepper (Matching Consumption History Style) -->
            <div class="chart-header-toolbar p-2.5 p-md-3 border-bottom border-secondary border-opacity-25 flex-shrink-0">
              <div class="chart-header-grid">
                
                <!-- LEFT ZONE: Card Header Title & Period Filter Selectors -->
                <div class="header-zone header-zone-left d-flex align-items-center gap-2 gap-sm-3 flex-wrap">
                  <div class="d-flex align-items-center gap-2 title-group">
                    <div class="section-icon-avatar d-flex align-items-center justify-content-center rounded-2">
                      <i class="bi bi-clock-history"></i>
                    </div>
                    <div>
                      <h4 class="section-title mb-0">Histórico de Sessões</h4>
                      <span class="text-secondary small d-none d-xxl-inline">{{ sessionsSubtitle }}</span>
                    </div>
                  </div>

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

                <!-- CENTER ZONE: Specific Month / Year Navigation Stepper -->
                <div class="header-zone header-zone-center d-flex align-items-center justify-content-center">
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

                <!-- RIGHT ZONE: Sessions KPIs -->
                <div class="header-zone header-zone-right d-flex align-items-center justify-content-end gap-2 flex-wrap">
                  <template v-if="!loading && !error">
                    <!-- Total Sessions KPI Pill -->
                    <div class="compact-kpi-pill d-flex align-items-center gap-2 rounded-3">
                      <div class="compact-kpi-icon sessions-icon d-flex align-items-center justify-content-center rounded-circle flex-shrink-0">
                        <i class="bi bi-ev-station"></i>
                      </div>
                      <div class="d-flex flex-column justify-content-center">
                        <span class="compact-kpi-label text-secondary text-uppercase fw-semibold">{{ kpiSessionsLabel }}</span>
                        <div class="d-flex align-items-baseline gap-1 lh-1">
                          <span class="compact-kpi-val text-light fw-bold text-monospace">{{ sessions.length }}</span>
                          <span class="compact-kpi-unit text-measure fw-bold">{{ sessions.length === 1 ? 'sessão' : 'sessões' }}</span>
                        </div>
                      </div>
                    </div>

                    <template v-if="sessions.length > 0">
                      <!-- Total Energy KPI Pill -->
                      <div class="compact-kpi-pill d-flex align-items-center gap-2 rounded-3">
                        <div class="compact-kpi-icon total-icon d-flex align-items-center justify-content-center rounded-circle flex-shrink-0">
                          <i class="bi bi-lightning-charge-fill"></i>
                        </div>
                        <div class="d-flex flex-column justify-content-center">
                          <span class="compact-kpi-label text-secondary text-uppercase fw-semibold">{{ kpiTotalLabel }}</span>
                          <div class="d-flex align-items-baseline gap-1 lh-1">
                            <span class="compact-kpi-val text-light fw-bold text-monospace">{{ formatKpiTotal(sessionsTotalKwh) }}</span>
                            <span class="compact-kpi-unit text-measure fw-bold">kWh</span>
                          </div>
                        </div>
                      </div>

                      <!-- Total Price / Cost KPI Pill -->
                      <div class="compact-kpi-pill d-flex align-items-center gap-2 rounded-3">
                        <div class="compact-kpi-icon cost-icon d-flex align-items-center justify-content-center rounded-circle flex-shrink-0">
                          <i class="bi bi-currency-euro"></i>
                        </div>
                        <div class="d-flex flex-column justify-content-center">
                          <span class="compact-kpi-label text-secondary text-uppercase fw-semibold">{{ kpiCostLabel }}</span>
                          <div class="d-flex align-items-baseline gap-1 lh-1">
                            <span class="compact-kpi-val text-warning fw-bold text-monospace">{{ sessionsTotalCost.toFixed(2) }}</span>
                            <span class="compact-kpi-unit text-warning fw-bold">€</span>
                          </div>
                        </div>
                      </div>
                    </template>
                  </template>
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
              
              <!-- Column Header Bar (Desktop & Large Screens) -->
              <div class="session-row-header d-none d-lg-grid mb-2 px-3 text-uppercase text-secondary">
                <div>Sessão / Horário</div>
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
                      <div class="session-time-text text-secondary d-flex align-items-center gap-1.5">
                        <span class="text-monospace">{{ formatTime(session.startTime) }}</span>
                        <i class="bi bi-arrow-right small opacity-50"></i>
                        <span v-if="session.endTime" class="text-monospace">{{ formatTime(session.endTime) }}</span>
                        <span v-else class="text-success fw-semibold">Em curso</span>
                      </div>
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
                  <div class="session-col-metric session-col-energy text-lg-end">
                    <div class="metric-mobile-label d-lg-none text-secondary">Energia</div>
                    <div class="metric-value-wrap">
                      <span class="val-primary text-light text-monospace">{{ session.energyKwh.toFixed(3) }}</span>
                      <span class="val-unit text-measure ms-1">kWh</span>
                    </div>
                  </div>

                  <!-- Col 4: Max Power (kW / W) -->
                  <div class="session-col-metric session-col-power text-lg-end">
                    <div class="metric-mobile-label d-lg-none text-secondary">Potência Máx</div>
                    <div class="metric-value-wrap">
                      <span class="val-primary text-light text-monospace">{{ session.maxWatts >= 1000 ? (session.maxWatts / 1000).toFixed(1) : session.maxWatts.toFixed(0) }}</span>
                      <span class="val-unit text-secondary ms-1">{{ session.maxWatts >= 1000 ? 'kW' : 'W' }}</span>
                    </div>
                  </div>

                  <!-- Col 5: Total Cost (€) -->
                  <div class="session-col-metric session-col-cost text-lg-end">
                    <div class="metric-mobile-label d-lg-none text-secondary">Custo</div>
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
    </div>

    <!-- DEFAULT VIEW (HOUSE / SOLAR / OTHERS) - Real Dynamic Consumption History Chart -->
    <div v-else class="row flex-fill overflow-hidden default-view-container">
      <!-- SVG Consumption Chart Column (Full Width) -->
      <div class="col-12 h-100 d-flex flex-column overflow-hidden">
        <div class="lucien-card flex-fill overflow-hidden d-flex flex-column">
          <div class="lucien-card-inner d-flex flex-column p-0 flex-fill overflow-hidden">
            
            <!-- Chart Header: Left (Title + Period Selectors), Center (Specific Month/Year), Right (KPIs) -->
            <div class="chart-header-toolbar p-2.5 p-md-3 border-bottom border-secondary border-opacity-25 flex-shrink-0">
              <div class="chart-header-grid">
                
                <!-- LEFT ZONE: Card Header Title & Period Filter Selectors -->
                <div class="header-zone header-zone-left d-flex align-items-center gap-2 gap-sm-3 flex-wrap">
                  <div class="d-flex align-items-center gap-2 title-group">
                    <div class="section-icon-avatar d-flex align-items-center justify-content-center rounded-2">
                      <i class="bi bi-bar-chart-line-fill"></i>
                    </div>
                    <div>
                      <h4 class="section-title mb-0">Histórico de Consumo</h4>
                      <span class="text-secondary small d-none d-xxl-inline">{{ graphSubtitle }}</span>
                    </div>
                  </div>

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

                <!-- CENTER ZONE: Specific Month / Year Navigation Stepper -->
                <div class="header-zone header-zone-center d-flex align-items-center justify-content-center">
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

                <!-- RIGHT ZONE: Compact Proportional KPIs -->
                <div class="header-zone header-zone-right d-flex align-items-center justify-content-end gap-2 flex-wrap">
                  <template v-if="!graphLoading && !graphError && graphData.length > 0">
                    <!-- Total Energy KPI Pill -->
                    <div class="compact-kpi-pill d-flex align-items-center gap-2 rounded-3">
                      <div class="compact-kpi-icon total-icon d-flex align-items-center justify-content-center rounded-circle flex-shrink-0">
                        <i class="bi bi-lightning-charge-fill"></i>
                      </div>
                      <div class="d-flex flex-column justify-content-center">
                        <span class="compact-kpi-label text-secondary text-uppercase fw-semibold">{{ kpiTotalLabel }}</span>
                        <div class="d-flex align-items-baseline gap-1 lh-1">
                          <span class="compact-kpi-val text-light fw-bold text-monospace">{{ formatKpiTotal(graphTotalKwh) }}</span>
                          <span class="compact-kpi-unit text-measure fw-bold">kWh</span>
                        </div>
                      </div>
                    </div>

                    <!-- Total Price / Cost KPI Pill -->
                    <div class="compact-kpi-pill d-flex align-items-center gap-2 rounded-3">
                      <div class="compact-kpi-icon cost-icon d-flex align-items-center justify-content-center rounded-circle flex-shrink-0">
                        <i class="bi bi-currency-euro"></i>
                      </div>
                      <div class="d-flex flex-column justify-content-center">
                        <span class="compact-kpi-label text-secondary text-uppercase fw-semibold">{{ kpiCostLabel }}</span>
                        <div class="d-flex align-items-baseline gap-1 lh-1">
                          <span class="compact-kpi-val text-warning fw-bold text-monospace">{{ graphTotalCost.toFixed(2) }}</span>
                          <span class="compact-kpi-unit text-warning fw-bold">€</span>
                        </div>
                      </div>
                    </div>

                    <!-- Peak KPI Pill -->
                    <div class="compact-kpi-pill d-flex align-items-center gap-2 rounded-3">
                      <div class="compact-kpi-icon peak-icon d-flex align-items-center justify-content-center rounded-circle flex-shrink-0">
                        <i class="bi bi-trophy-fill"></i>
                      </div>
                      <div class="d-flex flex-column justify-content-center">
                        <span class="compact-kpi-label text-secondary text-uppercase fw-semibold">{{ kpiPeakLabel }}</span>
                        <div class="d-flex align-items-baseline gap-1 lh-1">
                          <span class="compact-kpi-val text-light fw-bold text-monospace">{{ graphPeakDay ? formatKpiPeak(graphPeakDay.powerKwh) : '0' }}</span>
                          <span class="compact-kpi-unit text-measure fw-bold">kWh</span>
                          <span v-if="graphPeakDay" class="compact-kpi-sub text-secondary small ms-1 text-truncate">{{ graphPeakDay.formattedShortDate }}</span>
                        </div>
                      </div>
                    </div>
                  </template>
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
                  <i class="bi bi-cursor"></i>
                  <span>Passe o cursor ou toque numa barra para detalhes</span>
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

              <!-- Real Dynamic SVG Bar Chart with Day and Value on Every Bar -->
              <div class="svg-chart-container flex-fill position-relative d-flex align-items-center justify-content-center overflow-hidden">
                <svg viewBox="0 0 860 290" class="w-100 h-100 consumption-svg" preserveAspectRatio="none">
                  <defs>
                    <!-- Dynamic Theme Linear Gradient -->
                    <linearGradient :id="'barGradient-' + (type || 'default')" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.95" />
                      <stop offset="65%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.75" />
                      <stop offset="100%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.25" />
                    </linearGradient>

                    <!-- Active Hover Bar Gradient -->
                    <linearGradient id="barGradientActive" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" stop-color="#ffffff" stop-opacity="0.95" />
                      <stop offset="40%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.95" />
                      <stop offset="100%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.5" />
                    </linearGradient>

                    <!-- Peak Bar Gradient -->
                    <linearGradient id="barGradientPeak" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" stop-color="#fde047" stop-opacity="0.95" />
                      <stop offset="60%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.85" />
                      <stop offset="100%" :stop-color="'var(--measure-color, #38bdf8)'" stop-opacity="0.3" />
                    </linearGradient>
                  </defs>

                  <!-- Horizontal Grid Lines and Y-Axis Labels -->
                  <g class="grid-lines">
                    <g v-for="(line, lIdx) in chartGridLines" :key="'grid-' + lIdx">
                      <line 
                        x1="44" 
                        :y1="line.y" 
                        x2="845" 
                        :y2="line.y" 
                        :stroke="line.isBase ? 'rgba(255, 255, 255, 0.22)' : 'rgba(255, 255, 255, 0.06)'" 
                        :stroke-width="line.isBase ? '1.5' : '1'"
                        :stroke-dasharray="line.isBase ? '' : '3,3'"
                      />
                      <text 
                        x="37" 
                        :y="line.y + 3.5" 
                        fill="#94a3b8" 
                        font-size="10" 
                        text-anchor="end" 
                        font-family="monospace"
                      >
                        {{ line.val }}
                      </text>
                    </g>
                  </g>

                  <!-- Active Hover Guideline -->
                  <g v-if="hoveredDataIndex !== null && chartSvgPoints[hoveredDataIndex]">
                    <line 
                      :x1="chartSvgPoints[hoveredDataIndex].centerX" 
                      y1="20" 
                      :x2="chartSvgPoints[hoveredDataIndex].centerX" 
                      y2="248" 
                      stroke="rgba(255, 255, 255, 0.35)" 
                      stroke-width="1.5" 
                      stroke-dasharray="2,2"
                    />
                  </g>

                  <!-- Bars with Day Info and Values -->
                  <g class="chart-bars">
                    <g v-for="(pt, idx) in chartSvgPoints" :key="pt.id">
                      <!-- Bar Rect (When kWh > 0) -->
                      <rect 
                        v-if="pt.height > 0"
                        :x="pt.x" 
                        :y="pt.y" 
                        :width="pt.barWidth" 
                        :height="pt.height" 
                        :fill="hoveredDataIndex === idx ? 'url(#barGradientActive)' : (pt.isPeak ? 'url(#barGradientPeak)' : 'url(#barGradient-' + (type || 'default') + ')')" 
                        rx="3" 
                        :opacity="hoveredDataIndex !== null && hoveredDataIndex !== idx ? '0.45' : '1'"
                        class="chart-bar-rect"
                        :class="hoveredDataIndex === idx ? 'bar-active' : ''"
                      />
                      
                      <!-- Zero/Null Indicator Dot -->
                      <circle 
                        v-else 
                        :cx="pt.centerX" 
                        cy="248" 
                        r="1.5" 
                        fill="rgba(255, 255, 255, 0.25)" 
                      />

                      <!-- Value Text on Top of Each Bar -->
                      <text 
                        v-if="pt.height > 0"
                        :x="pt.centerX" 
                        :y="Math.max(16, pt.y - 6)" 
                        :fill="hoveredDataIndex === idx ? '#ffffff' : (pt.isPeak ? '#fde047' : 'rgba(226, 232, 240, 0.88)')" 
                        :font-size="chartSvgPoints.length <= 15 ? '10' : (chartSvgPoints.length <= 31 ? '8.5' : '7.5')" 
                        :font-weight="hoveredDataIndex === idx || pt.isPeak ? 'bold' : '600'"
                        text-anchor="middle"
                        font-family="system-ui, -apple-system, monospace"
                        class="chart-bar-value"
                      >
                        {{ pt.formattedVal }}
                      </text>

                      <!-- Active Top Highlight Circle -->
                      <circle 
                        v-if="hoveredDataIndex === idx && pt.height > 0"
                        :cx="pt.centerX" 
                        :cy="pt.y" 
                        r="3.5" 
                        fill="#ffffff" 
                        :stroke="'var(--measure-color, #38bdf8)'" 
                        stroke-width="1.5" 
                      />

                      <!-- Day Label (Day Number for Each Bar) -->
                      <text 
                        :x="pt.centerX" 
                        y="266" 
                        :fill="hoveredDataIndex === idx ? 'var(--measure-color, #38bdf8)' : (pt.isPeak ? '#fde047' : '#94a3b8')" 
                        :font-size="chartSvgPoints.length <= 15 ? '11' : (chartSvgPoints.length <= 31 ? '9.5' : '8')" 
                        :font-weight="hoveredDataIndex === idx || pt.isPeak ? 'bold' : '500'"
                        text-anchor="middle"
                        font-family="monospace"
                        class="chart-day-label"
                      >
                        {{ pt.dayNumber }}
                      </text>

                      <!-- Active Day Indicator Point -->
                      <circle 
                        v-if="hoveredDataIndex === idx"
                        :cx="pt.centerX" 
                        cy="276" 
                        r="2" 
                        fill="var(--measure-color, #38bdf8)" 
                      />

                      <!-- Invisible Full-Height Trigger Hitbox for Easy Touch/Hover -->
                      <rect 
                        :x="pt.slotLeft" 
                        y="10" 
                        :width="pt.slotWidth" 
                        height="275" 
                        fill="transparent" 
                        class="chart-hitbox"
                        @mouseenter="hoveredDataIndex = idx"
                        @mouseleave="onMouseLeaveSlot(idx)"
                        @click="hoveredDataIndex = idx"
                        @touchstart.passive="hoveredDataIndex = idx"
                      />
                    </g>
                  </g>
                </svg>
              </div>

            </div>

          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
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
        return 'text-danger blink-1';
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
      if (this.hoveredDataIndex !== null && this.chartSvgPoints[this.hoveredDataIndex]) {
        return this.chartSvgPoints[this.hoveredDataIndex];
      }
      return null;
    },
    chartSvgPoints() {
      if (!this.graphData || this.graphData.length === 0) return [];

      const svgWidth = 860;
      const svgHeight = 290;
      const paddingLeft = 44;
      const paddingRight = 18;
      const paddingTop = 32;
      const paddingBottom = 42;

      const plotWidth = svgWidth - paddingLeft - paddingRight;
      const plotHeight = svgHeight - paddingTop - paddingBottom;

      const count = this.graphData.length;
      const slotWidth = plotWidth / count;
      const barWidth = Math.max(4, Math.min(count <= 12 ? 38 : (count <= 24 ? 22 : 18), slotWidth * 0.72));

      const maxVal = Math.max(1, this.graphMaxKwh) * 1.18;

      return this.graphData.map((pt, index) => {
        const centerX = paddingLeft + (index + 0.5) * slotWidth;
        const x = centerX - barWidth / 2;
        const kwh = pt.powerKwh !== null ? pt.powerKwh : 0;
        const height = (kwh / maxVal) * plotHeight;
        const y = paddingTop + plotHeight - height;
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
          x,
          y,
          centerX,
          barWidth,
          height,
          slotWidth,
          slotLeft: paddingLeft + index * slotWidth,
          formattedVal,
          isPeak: Boolean(this.graphPeakDay && this.graphPeakDay.id === pt.id && pt.powerKwh > 0)
        };
      });
    },
    chartGridLines() {
      const svgHeight = 290;
      const paddingTop = 32;
      const paddingBottom = 42;
      const plotHeight = svgHeight - paddingTop - paddingBottom;

      const maxVal = Math.max(1, this.graphMaxKwh) * 1.18;
      const steps = 4;
      const lines = [];

      for (let i = 0; i <= steps; i++) {
        const ratio = i / steps;
        const val = maxVal * ratio;
        const y = paddingTop + plotHeight - (ratio * plotHeight);
        lines.push({
          y,
          val: val >= 10 ? val.toFixed(0) : val.toFixed(1),
          isBase: i === 0
        });
      }
      return lines;
    }
  },
  watch: {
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
    onMouseLeaveSlot(idx) {
      // keep active point for touch clarity or reset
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

.header-container {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 1rem;
}

.header-left {
  justify-self: start;
}

.header-center {
  justify-self: center;
}

.header-right {
  justify-self: end;
}

.text-measure {
  color: var(--measure-color, #38bdf8) !important;
}

.icon-avatar {
  width: 2.75rem;
  height: 2.75rem;
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.12);
  color: var(--measure-color, #38bdf8);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.25);
  font-size: 1.3rem;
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
  font-size: 1.45rem;
  letter-spacing: -0.01em;
  line-height: 1.2;
}

.page-subtitle {
  color: var(--measure-color, #38bdf8);
  font-size: 0.72rem;
  letter-spacing: 0.06em;
  font-weight: 700;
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
  padding: 0.5rem 1.15rem;
  border-radius: 0.75rem;
  font-weight: 600;
  font-size: 0.925rem;
  letter-spacing: -0.01em;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.btn-back .back-icon {
  color: var(--measure-color, #38bdf8);
  font-size: 1.05rem;
  transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), color 0.2s ease, filter 0.2s ease;
}

.btn-back:hover {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.12);
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.4);
  color: #ffffff;
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(var(--measure-color-rgb, 56, 189, 248), 0.18);
}

.btn-back:hover .back-icon {
  transform: translateX(-3px);
  filter: brightness(1.2);
}

.btn-back:active {
  transform: translateY(0) scale(0.98);
}

.btn-measure {
  color: var(--measure-color, #38bdf8);
  border: 1px solid rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.08);
  font-weight: 600;
  border-radius: 0.75rem;
  padding: 0.5rem 1.15rem;
  font-size: 0.925rem;
  letter-spacing: -0.01em;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.btn-measure:hover:not(:disabled) {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.2);
  border-color: var(--measure-color, #38bdf8);
  color: #ffffff;
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(var(--measure-color-rgb, 56, 189, 248), 0.25);
}

.btn-measure:active:not(:disabled) {
  transform: translateY(0) scale(0.98);
}

.btn-measure-outline {
  color: var(--measure-color, #38bdf8);
  border: 1px dashed rgba(var(--measure-color-rgb, 56, 189, 248), 0.5);
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.06);
  font-weight: 600;
  border-radius: 0.75rem;
  padding: 0.45rem 1rem;
  font-size: 0.875rem;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.btn-measure-outline:hover {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.16);
  border-color: var(--measure-color, #38bdf8);
  border-style: solid;
  color: #ffffff;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(var(--measure-color-rgb, 56, 189, 248), 0.2);
}

.btn-measure-outline:active {
  transform: translateY(0) scale(0.98);
}

.badge-mock-indicator {
  background: rgba(251, 191, 36, 0.12);
  border: 1px solid rgba(251, 191, 36, 0.35);
  color: #fbbf24;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  backdrop-filter: blur(8px);
}

.power-detail-container .lucien-card {
  position: relative;
  padding: 1px;
  background: linear-gradient(180deg, rgba(var(--measure-color-rgb, 56, 189, 248), 0.5) 0%, rgba(255, 255, 255, 0.03) 100%);
  border-radius: 1.5rem;
  overflow: hidden;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5), 0 0 18px -4px rgba(var(--measure-color-rgb, 56, 189, 248), 0.18);
}

.power-detail-container .lucien-card-inner {
  background: linear-gradient(180deg, #131b38 0%, #090e24 100%);
  border-radius: calc(1.5rem - 1px);
  height: 100%;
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
  font-family: "Chivo Mono", monospace;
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
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.28);
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
  display: grid;
  grid-template-columns: minmax(220px, 2fr) minmax(140px, 1.2fr) minmax(130px, 1fr) minmax(120px, 1fr) minmax(110px, 0.9fr);
  align-items: center;
  column-gap: 1.25rem;
}

.session-row-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 3.5px;
  background: linear-gradient(180deg, var(--measure-color, #38bdf8), transparent);
  opacity: 0;
  transition: opacity 0.2s ease;
}

.session-row-card:hover {
  transform: translateY(-1.5px);
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.38);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.42), 0 0 14px rgba(var(--measure-color-rgb, 56, 189, 248), 0.12);
}

.session-row-card:hover::before {
  opacity: 1;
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
  box-shadow: 0 0 10px rgba(52, 211, 153, 0.25);
}

/* Date and Time Typography */
.session-date-text {
  font-size: 0.95rem;
  letter-spacing: -0.01em;
  line-height: 1.2;
}

.session-time-text {
  font-size: 0.8rem;
  font-weight: 500;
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
  animation: pulse-glow 1.5s infinite ease-in-out;
}

@keyframes pulse-glow {
  0% { transform: scale(0.9); opacity: 0.8; }
  50% { transform: scale(1.3); opacity: 1; box-shadow: 0 0 10px #34d399; }
  100% { transform: scale(0.9); opacity: 0.8; }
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
  filter: drop-shadow(0 2px 4px rgba(234, 179, 8, 0.28));
}

.val-unit {
  font-size: 0.8rem;
  font-weight: 600;
}

.val-cost-unit {
  font-size: 0.95rem !important;
  font-weight: 800 !important;
  color: #f59e0b !important;
  text-shadow: 0 1px 3px rgba(245, 158, 11, 0.3);
}

.fs-cost-hero {
  font-size: 2.35rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: white;
  background: linear-gradient(180deg, #ffffff 0%, #ffffff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 2px 6px rgba(234, 179, 8, 0.3));
}

.fs-cost-unit {
  font-size: 1.25rem;
  font-weight: 800;
  color: #f59e0b;
}

/* Responsive adjustments for Tablets & Mobile Screens */
@media (max-width: 991px) {
  .session-row-card {
    display: grid;
    grid-template-columns: 1fr auto;
    row-gap: 0.75rem;
    column-gap: 0.75rem;
    padding: 0.95rem 1.1rem;
  }

  .session-col-primary {
    grid-column: 1;
  }

  .session-col-status {
    grid-column: 2;
    justify-self: end;
    align-self: center;
  }

  .session-col-metric {
    background: rgba(0, 0, 0, 0.25);
    padding: 0.45rem 0.75rem;
    border-radius: 0.55rem;
    border: 1px solid rgba(255, 255, 255, 0.04);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .session-col-energy {
    grid-column: 1 / -1;
  }

  .session-col-power {
    grid-column: 1 / -1;
  }

  .session-col-cost {
    grid-column: 1 / -1;
    background: linear-gradient(135deg, rgba(245, 158, 11, 0.12) 0%, rgba(245, 158, 11, 0.04) 100%) !important;
    border: 1px solid rgba(245, 158, 11, 0.25) !important;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
  }

  .metric-mobile-label {
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }
}

@media (min-width: 576px) and (max-width: 991px) {
  .session-row-card {
    grid-template-columns: repeat(3, 1fr);
  }

  .session-col-primary {
    grid-column: 1 / 3;
  }

  .session-col-status {
    grid-column: 3 / 4;
  }

  .session-col-energy {
    grid-column: 1 / 2;
    flex-direction: column;
    align-items: flex-start;
  }

  .session-col-power {
    grid-column: 2 / 3;
    flex-direction: column;
    align-items: flex-start;
  }

  .session-col-cost {
    grid-column: 3 / 4;
    flex-direction: column;
    align-items: flex-start;
    background: linear-gradient(135deg, rgba(245, 158, 11, 0.12) 0%, rgba(245, 158, 11, 0.04) 100%) !important;
    border: 1px solid rgba(245, 158, 11, 0.25) !important;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
  }

  .session-col-energy .metric-mobile-label,
  .session-col-power .metric-mobile-label,
  .session-col-cost .metric-mobile-label {
    margin-bottom: 0.15rem;
  }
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
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 1rem;
  width: 100%;
}

.header-zone-left {
  justify-self: start;
}

.header-zone-center {
  justify-self: center;
}

.header-zone-right {
  justify-self: end;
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
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(10px);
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

.btn-period-tab:hover:not(.active) {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.12);
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
  color: #ffffff;
}

.btn-period-tab.active {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.22);
  color: var(--measure-color, #38bdf8);
  border: 1px solid var(--measure-color, #38bdf8);
  font-weight: 700;
  box-shadow: 0 2px 8px rgba(var(--measure-color-rgb, 56, 189, 248), 0.25);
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
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(10px);
  transition: all 0.2s ease;
}

.period-stepper-control:hover {
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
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

.btn-stepper:hover:not(:disabled) {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.15);
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.3);
  color: var(--measure-color, #38bdf8);
}

/* Compact Proportional KPIs (Right Zone) */
.compact-kpi-pill {
  height: 2.5rem;
  min-height: 2.5rem;
  display: inline-flex;
  align-items: center;
  background: linear-gradient(135deg, rgba(15, 23, 42, 0.8) 0%, rgba(30, 41, 59, 0.5) 100%);
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 0.65rem;
  padding: 0.2rem 0.65rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(10px);
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.compact-kpi-pill:hover {
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35), 0 0 10px rgba(var(--measure-color-rgb, 56, 189, 248), 0.12);
  transform: translateY(-1px);
}

.compact-kpi-icon {
  width: 1.85rem;
  height: 1.85rem;
  font-size: 0.8rem;
}

.total-icon {
  background: rgba(56, 189, 248, 0.15);
  color: #38bdf8;
  border: 1px solid rgba(56, 189, 248, 0.25);
}

.sessions-icon {
  background: rgba(168, 85, 247, 0.15);
  color: #a855f7;
  border: 1px solid rgba(168, 85, 247, 0.25);
}

.cost-icon {
  background: rgba(245, 158, 11, 0.15);
  color: #f59e0b;
  border: 1px solid rgba(245, 158, 11, 0.25);
}

.peak-icon {
  background: rgba(250, 204, 21, 0.15);
  color: #facc15;
  border: 1px solid rgba(250, 204, 21, 0.25);
}

.compact-kpi-label {
  font-size: 0.62rem;
  letter-spacing: 0.05em;
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.15rem;
}

.compact-kpi-val {
  font-size: 0.98rem;
  line-height: 1;
  letter-spacing: -0.01em;
}

.compact-kpi-unit {
  font-size: 0.72rem;
  line-height: 1;
}

.compact-kpi-cost {
  font-size: 0.75rem;
  line-height: 1;
}

.compact-kpi-sub {
  font-size: 0.7rem;
  line-height: 1;
  max-width: 70px;
}

@media (max-width: 1200px) {
  .chart-header-grid {
    grid-template-columns: auto 1fr auto;
    gap: 0.75rem;
  }
}

@media (max-width: 991px) {
  .chart-header-grid {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 0.75rem;
  }
  
  .header-zone-left {
    width: 100%;
    justify-content: space-between;
  }
  
  .header-zone-center {
    order: 2;
    justify-self: start;
  }
  
  .header-zone-right {
    order: 3;
    justify-self: end;
  }
}

@media (max-width: 576px) {
  .chart-header-grid {
    flex-direction: column;
    align-items: stretch;
    gap: 0.65rem;
  }
  
  .header-zone-left {
    flex-direction: column;
    align-items: flex-start !important;
    gap: 0.5rem;
  }
  
  .header-zone-left .period-filter-group {
    width: 100%;
  }
  
  .header-zone-left .btn-period-tab {
    flex: 1;
  }
  
  .header-zone-center {
    width: 100%;
  }
  
  .header-zone-center .period-stepper-control {
    width: 100%;
    justify-content: space-between;
  }
  
  .header-zone-right {
    width: 100%;
    justify-content: space-between;
  }
  
  .header-zone-right .compact-kpi-pill {
    flex: 1;
  }

  .compact-kpi-pill {
    padding: 0.35rem 0.55rem !important;
    min-height: 2.35rem;
    height: 2.35rem;
    gap: 0.35rem !important;
  }
  
  .compact-kpi-icon {
    width: 1.55rem;
    height: 1.55rem;
    font-size: 0.7rem;
  }

  .compact-kpi-label {
    font-size: 0.58rem;
  }
  
  .compact-kpi-val {
    font-size: 0.88rem;
  }
  
  .compact-kpi-unit {
    font-size: 0.65rem;
  }
  
  .compact-kpi-cost {
    font-size: 0.68rem;
  }

  .btn-period-tab {
    padding: 0 0.55rem;
    font-size: 0.75rem;
  }
}

/* Interactive Floating Detail Bar */
.chart-active-detail-strip {
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(255, 255, 255, 0.08);
  min-height: 2.5rem;
  backdrop-filter: blur(10px);
  transition: all 0.2s ease;
}

.chart-active-detail-strip.active {
  background: rgba(var(--measure-color-rgb, 56, 189, 248), 0.08);
  border-color: rgba(var(--measure-color-rgb, 56, 189, 248), 0.35);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3);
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

/* SVG Chart Elements */
.svg-chart-container {
  min-height: 220px;
  max-height: 400px;
}

.consumption-svg {
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.3));
}

.chart-bar-rect {
  transition: opacity 0.2s ease, fill 0.2s ease;
  cursor: pointer;
}

.chart-bar-rect.bar-active {
  filter: drop-shadow(0 0 8px rgba(var(--measure-color-rgb, 56, 189, 248), 0.75));
}

.chart-bar-value {
  pointer-events: none;
  filter: drop-shadow(0 1px 2px rgba(0, 0, 0, 0.8));
  user-select: none;
}

.chart-day-label {
  pointer-events: none;
  user-select: none;
}

.chart-hitbox {
  cursor: pointer;
}

/* Default View Container Scroll on Mobile */
@media (max-width: 991px) {
  .default-view-container {
    overflow-y: auto !important;
  }
}

@media (max-width: 576px) {
  .header-container {
    gap: 0.5rem;
  }

  .page-title {
    font-size: 1.15rem;
  }

  .page-subtitle {
    font-size: 0.65rem;
  }

  .icon-avatar {
    width: 2.25rem;
    height: 2.25rem;
    font-size: 1.1rem;
  }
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
