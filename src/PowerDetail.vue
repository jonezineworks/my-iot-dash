<template>
  <div class="flex-fill d-flex flex-column p-4 overflow-hidden">
    <div class="d-flex align-items-center justify-content-between mb-4">
      <div class="d-flex align-items-center">
        <button type="button" class="btn btn-outline-light btn-sm me-3" @click="$emit('close')">
          <i class="bi bi-arrow-left"></i> Voltar
        </button>
        <h2 class="text-info mb-0">
          <i class="bi me-2" :class="titleIcon"></i> {{ title }} - {{ isCarSession ? 'Histórico de Carregamento' : 'Detalhes' }}
        </h2>
      </div>

      <div v-if="isCarSession" class="d-flex align-items-center">
        <button type="button" class="btn btn-outline-info btn-sm px-3" @click="fetchSessions" :disabled="loading">
          <i class="bi bi-arrow-clockwise me-1" :class="loading ? 'spin' : ''"></i> Atualizar
        </button>
      </div>
    </div>

    <!-- CAR1 / CAR2 VIEW (Charging Sessions History) -->
    <div v-if="isCarSession" class="row flex-fill overflow-hidden">
      <!-- Sessions Table Column (Full width) -->
      <div class="col-12 h-100 d-flex flex-column overflow-hidden">
        <div class="lucien-card h-100">
          <div class="lucien-card-inner d-flex flex-column p-0 overflow-hidden">
            <div class="p-3 border-bottom border-secondary border-opacity-25 d-flex justify-content-between align-items-center">
              <h4 class="text-info mb-0"><i class="bi bi-clock-history me-2"></i>Sessões de Carregamento</h4>
              <span v-if="!loading && !error" class="badge bg-primary bg-opacity-25 text-info border border-info border-opacity-25">{{ sessions.length }} sessões</span>
            </div>

            <!-- Loading State -->
            <div v-if="loading" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5">
              <div class="spinner-border text-info mb-3" role="status"></div>
              <p class="text-secondary mb-0">A carregar histórico de sessões...</p>
            </div>

            <!-- Error State -->
            <div v-else-if="error" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5 px-3 text-center">
              <i class="bi bi-exclamation-triangle text-warning fs-1 mb-2"></i>
              <p class="text-danger mb-3">{{ error }}</p>
              <button class="btn btn-outline-info btn-sm px-4" @click="fetchSessions">Tentar novamente</button>
            </div>

            <!-- Empty State -->
            <div v-else-if="sessions.length === 0" class="d-flex flex-column align-items-center justify-content-center flex-fill py-5 text-center">
              <i class="bi bi-inbox text-secondary fs-1 mb-2"></i>
              <p class="text-secondary mb-0">Nenhuma sessão de carregamento registada.</p>
            </div>

            <!-- Table State -->
            <div v-else class="table-responsive flex-fill overflow-auto p-2">
              <table class="table table-dark table-hover align-middle mb-0 custom-table">
                <thead class="sticky-top bg-dark-navy text-secondary small text-uppercase">
                  <tr>
                    <th>Início</th>
                    <th>Fim</th>
                    <th class="text-end">Duração</th>
                    <th class="text-end">Energia</th>
                    <th class="text-end">Potência Máx</th>
                    <th class="text-end">Custo</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="session in sessions" :key="session.id">
                    <td>
                      <div class="fw-semibold text-light">{{ formatDate(session.startTime) }}</div>
                      <div class="small text-secondary">{{ formatTime(session.startTime) }}</div>
                    </td>
                    <td>
                      <div v-if="session.endTime">
                        <div class="fw-semibold text-light">{{ formatDate(session.endTime) }}</div>
                        <div class="small text-secondary">{{ formatTime(session.endTime) }}</div>
                      </div>
                      <span v-else class="badge bg-success bg-opacity-25 text-success">Em curso</span>
                    </td>
                    <td class="text-end text-monospace text-info">
                      {{ formatDuration(session.durationSeconds) }}
                    </td>
                    <td class="text-end text-monospace">
                      <span class="text-light fw-bold">{{ session.energyKwh.toFixed(3) }}</span> <span class="small text-info">kWh</span>
                    </td>
                    <td class="text-end text-monospace">
                      <span class="text-light">{{ session.maxWatts.toFixed(0) }}</span> <span class="small text-secondary">W</span>
                    </td>
                    <td class="text-end text-monospace text-warning">
                      {{ (session.totalPrice > 0 && session.totalPrice < 0.01) ? session.totalPrice.toFixed(4) : session.totalPrice.toFixed(2) }} <span class="small">€</span>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- DEFAULT VIEW (HOUSE / SOLAR / OTHERS) -->
    <div v-else class="row flex-fill overflow-hidden">
      <!-- Mock SVG Chart Column (2/3) -->
      <div class="col-8 h-100">
        <div class="lucien-card h-100">
          <div class="lucien-card-inner d-flex flex-column align-items-center justify-content-center">
            <h4 class="text-info mb-4">Histórico de Consumo (Mock)</h4>
            <svg viewBox="0 0 400 200" class="w-100 h-auto" style="max-height: 300px;">
              <!-- Simple Mock Bar Chart SVG -->
              <rect x="10" y="100" width="40" height="80" fill="#5c9cff" rx="4" />
              <rect x="60" y="80" width="40" height="100" fill="#5c9cff" rx="4" />
              <rect x="110" y="120" width="40" height="60" fill="#5c9cff" rx="4" />
              <rect x="160" y="60" width="40" height="120" fill="#5c9cff" rx="4" />
              <rect x="210" y="90" width="40" height="90" fill="#5c9cff" rx="4" />
              <rect x="260" y="110" width="40" height="70" fill="#5c9cff" rx="4" />
              <rect x="310" y="70" width="40" height="110" fill="#5c9cff" rx="4" />
              
              <!-- Baseline -->
              <line x1="0" y1="180" x2="360" y2="180" stroke="#64748b" stroke-width="2" />
              
              <!-- Labels -->
              <text x="15" y="195" fill="#64748b" font-size="10">Seg</text>
              <text x="65" y="195" fill="#64748b" font-size="10">Ter</text>
              <text x="115" y="195" fill="#64748b" font-size="10">Qua</text>
              <text x="165" y="195" fill="#64748b" font-size="10">Qui</text>
              <text x="215" y="195" fill="#64748b" font-size="10">Sex</text>
              <text x="265" y="195" fill="#64748b" font-size="10">Sáb</text>
              <text x="315" y="195" fill="#64748b" font-size="10">Dom</text>
            </svg>
            <p class="text-muted mt-4 small">Visualização simplificada para ambiente mobile.</p>
          </div>
        </div>
      </div>

      <!-- Details Column (1/3) -->
      <div class="col-4 h-100 overflow-auto">
        <div class="lucien-card h-100">
          <div class="lucien-card-inner shadow">
            <h4 class="text-info border-bottom border-secondary border-opacity-25 pb-2 mb-3">Informação Geral</h4>
            <div class="mb-4">
              <p class="text-secondary mb-1 small">POTÊNCIA ATUAL</p>
              <h2 class="text-monospace mb-0 status-transition" :class="statusClass">
                {{ (data?.Power ?? 0).toFixed(0) }} <span class="small" :class="statusClass ? statusClass : 'text-info'">W</span>
              </h2>
            </div>

            <div class="mb-4">
              <p class="text-secondary mb-1 small">TOTAL HOJE</p>
              <h3 class="text-monospace mb-0">
                {{ (data?.Today ?? 0).toFixed(3) }} <span class="text-info small">kWh</span>
              </h3>
            </div>

            <h4 class="text-info border-bottom border-secondary border-opacity-25 pb-2 mb-3 mt-5">Contabilidade</h4>
            <div class="mb-4">
              <p class="text-secondary mb-1 small">CUSTO ESTIMADO (MÊS)</p>
              <h2 class="text-monospace mb-0 text-warning">
                {{ ((data?.Today ?? 0) * 30 * 0.14).toFixed(2) }} <span class="small">€</span>
              </h2>
              <p class="text-muted small">* Baseado em projeção mensal</p>
            </div>

            <div class="mb-4">
              <p class="text-secondary mb-1 small">POUPANÇA CO2</p>
              <h3 class="text-monospace mb-0 text-success">
                {{ ((data?.Today ?? 0) * 0.233).toFixed(2) }} <span class="small">kg</span>
              </h3>
            </div>

            <div class="mt-auto pt-4">
              <div class="alert alert-info bg-opacity-10 border-info text-info small py-2 px-3">
                <i class="bi bi-info-circle-fill me-2"></i>
                Dados atualizados em tempo real via WebSocket.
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
  },
  emits: ['close'],
  data() {
    return {
      sessions: [],
      loading: false,
      error: null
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
    }
  },
  watch: {
    type: {
      immediate: true,
      handler() {
        if (this.isCarSession) {
          this.fetchSessions();
        }
      }
    },
    server() {
      if (this.isCarSession) {
        this.fetchSessions();
      }
    }
  },
  methods: {
    fetchSessions() {
      if (!this.isCarSession) return;
      this.loading = true;
      this.error = null;

      let serverHost = this.server || '192.168.0.2:1880';
      if (!serverHost.startsWith('http://') && !serverHost.startsWith('https://')) {
        serverHost = 'http://' + serverHost;
      }
      const url = `${serverHost}/chargeSessions/${this.type}`;

      fetch(url)
        .then(response => {
          if (!response.ok) {
            throw new Error(`Erro na resposta do servidor (${response.status})`);
          }
          return response.json();
        })
        .then(data => {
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

.custom-table {
  --bs-table-bg: transparent;
  --bs-table-hover-bg: rgba(92, 156, 255, 0.08);
  border-collapse: separate;
  border-spacing: 0;
}

.custom-table th {
  padding: 0.85rem 1rem;
  background-color: #0d143c;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  letter-spacing: 0.5px;
}

.custom-table td {
  padding: 0.85rem 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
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
