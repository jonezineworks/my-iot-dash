<script xmlns="http://www.w3.org/1999/html">
import gsap from 'gsap';
import PowerStatus from "@/PowerStatus.vue";
import PowerDetail from "@/PowerDetail.vue";

export default {
  components: {PowerStatus, PowerDetail},
  // Properties returned from data() become reactive state
  // and will be exposed on `this`.
  data() {
    return {
      myIotServer: "localhost:1880",
      myIotServerConnected: false,
      showHouse: true,
      showSolar: true,
      showCar1: false,
      showCar2: false,
      showWeather: true,
      showClock: true,
      showTotalToday: true,
      showTotalMonth: true,
      showTotal: true,
      currentTime: "",
      currentDate: "",
      houseData: {Power: 0, Today: 0},
      houseDataPower: 0,
      solarData: {Power: 0, Today: 0},
      solarDataPower: 0,
      car1Data: {Power: 0, Today: 0},
      car2Data: {Power: 0, Today: 0},
      weatherData: {description: "", temp: 0, humidity: 0, icon: ""},
      internetCheck: {online: false},
      selectedPower: null,
      reconnectDelay: 1000,
      energyConfig: {
        energyPriceKwh: {
          peak: 0.15,
          offPeak: 0.15,
          shoulder: 0.15
        },
        gridAccessKwh: 0.0607,
        contractedPowerKw: 6.9,
        warningThreshold: 80,
        dangerThreshold: 100,
        pricePerKwDay: 0.18,
        billingDays: 30,
        billingDateDay: 28,
        fixedCosts: {
          audiovisualFee: 3.02,
          dgegFee: 0.30
        },
        vat: {
          rate: 0.23,
          reducedRate: 0.06,
          reducedRateKwh: 300,
          useReduced: false
        },
        iecTaxKwh: 0.001,
        billingCycle: 2
      }
    }
  },

  // Methods are functions that mutate state and trigger updates.
  // They can be bound ays event handlers in templates.
  watch: {
    'energyConfig.billingCycle'(newVal) {
      if (newVal === 0) { // simple
        this.energyConfig.energyPriceKwh.offPeak = this.energyConfig.energyPriceKwh.peak;
        this.energyConfig.energyPriceKwh.shoulder = this.energyConfig.energyPriceKwh.peak;
      } else if (newVal === 1) { // bi-hourly
        this.energyConfig.energyPriceKwh.shoulder = this.energyConfig.energyPriceKwh.offPeak;
      }
    },
    'energyConfig.energyPriceKwh.peak'(newVal) {
      if (this.energyConfig.billingCycle === 0) { // simple
        this.energyConfig.energyPriceKwh.offPeak = newVal;
        this.energyConfig.energyPriceKwh.shoulder = newVal;
      }
    },
    'energyConfig.contractedPowerKw'(newVal) {
      // Handled by @change
    },
    'energyConfig.warningThreshold'(newVal) {
      // Handled by @change
    },
    'energyConfig.dangerThreshold'(newVal) {
      // Handled by @change
    },
    showHouse(newVal) {
      this.saveConfig();
    },
    showSolar(newVal) {
      this.saveConfig();
    },
    showCar1(newVal) {
      this.saveConfig();
    },
    showCar2(newVal) {
      this.saveConfig();
    },
    showWeather(newVal) {
      this.saveConfig();
    },
    showClock(newVal) {
      this.saveConfig();
    },
    showTotalToday(newVal) {
      this.saveConfig();
    },
    showTotalMonth(newVal) {
      this.saveConfig();
      if (newVal) {
        this.updateMonthTotals();
        if (!this.monthTotalsInterval) {
          this.monthTotalsInterval = setInterval(this.updateMonthTotals, 5 * 60 * 1000);
        }
      } else if (this.monthTotalsInterval) {
        clearInterval(this.monthTotalsInterval);
        this.monthTotalsInterval = null;
      }
    },
    showTotal(newVal) {
      this.saveConfig();
    },
    houseData(data) {
      gsap.to(this, {duration: 6, houseDataPower: Number(data?.Power ?? 0) || 0})
    },
    solarData(data) {
      gsap.to(this, {duration: 6, solarDataPower: Number(data?.Power ?? 0) || 0})
    }
  },
  computed: {
    mainGlowClass() {
      if (!this.energyConfig.contractedPowerKw || !this.houseData || (this.houseData?.Power ?? 0) === 0) return 'bg-main-glow';

      const usagePercent = ((this.houseData?.Power ?? 0) / (this.energyConfig.contractedPowerKw * 1000)) * 100;

      if (this.energyConfig.dangerThreshold > 0 && usagePercent >= this.energyConfig.dangerThreshold) {
        return 'bg-main-glow-danger';
      } else if (this.energyConfig.warningThreshold > 0 && usagePercent >= this.energyConfig.warningThreshold) {
        return 'bg-main-glow-warning';
      }

      return 'bg-main-glow';
    }
  },
  methods: {
    saveConfig() {
      window.localStorage.setItem("myIotServer", this.myIotServer);
      window.localStorage.setItem("showHouse", this.showHouse);
      window.localStorage.setItem("showSolar", this.showSolar);
      window.localStorage.setItem("showCar1", this.showCar1);
      window.localStorage.setItem("showCar2", this.showCar2);
      window.localStorage.setItem("showWeather", this.showWeather);
      window.localStorage.setItem("showClock", this.showClock);
      window.localStorage.setItem("showTotalToday", this.showTotalToday);
      window.localStorage.setItem("showTotalMonth", this.showTotalMonth);
      window.localStorage.setItem("showTotal", this.showTotal);
      window.localStorage.setItem("energyConfig", JSON.stringify(this.energyConfig));

      fetch('http://' + this.myIotServer + '/energyConfig', {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(this.energyConfig),
      })
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        console.log('Energy config updated successfully');
      })
      .catch(error => {
        console.error('Error updating energy config:', error);
      });
    },
    connectWebsocket() {
      let that = this;
      console.log("Starting connection to WebSocket Server");

      if (this.connection) {
        console.log("Closing existing connection");
        this.connection.onclose = null; // Prevent auto-reconnect during manual switch
        this.connection.close();
      }

      this.connection = new WebSocket("ws://" + this.myIotServer + "/");

      this.connection.onmessage = function (event) {
        try {
          let wsData = JSON.parse(event.data);
          if (wsData.measureType === 'house') {
            that.houseData = {...that.houseData, ...wsData};
            if (that.selectedPower && that.selectedPower.type === 'house') that.selectedPower.data = that.houseData;
          }
          if (wsData.measureType === 'solar') {
            that.solarData = {...that.solarData, ...wsData};
            if (that.selectedPower && that.selectedPower.type === 'solar') that.selectedPower.data = that.solarData;
          }
        if (wsData.measureType === 'car1') {
            that.car1Data = {...that.car1Data, ...wsData};
            if (that.selectedPower && that.selectedPower.type === 'car1') that.selectedPower.data = that.car1Data;
        }
        if (wsData.measureType === 'car2') {
            that.car2Data = {...that.car2Data, ...wsData};
            if (that.selectedPower && that.selectedPower.type === 'car2') that.selectedPower.data = that.car2Data;
        }
          if (wsData.measureType === 'weather') {
            that.weatherData = wsData;
          }
          if (wsData.measureType === 'internetCheck') {
            that.internetCheck = wsData;
          }
        } catch (e) {
          console.error("Error parsing WebSocket message", e);
        }
      };

      this.connection.onopen = function (event) {
        console.log("Successfully connected to the WebSocket server");
        that.getWeather();
        that.checkInternet();
        that.myIotServerConnected = true;
        that.reconnectDelay = 1000; // Reset delay on successful connection
        that.startHeartbeat();
      };

      this.connection.onclose = function () {
        console.log("WebSocket connection closed. Attempting to reconnect...");
        that.stopHeartbeat();
        that.myIotServerConnected = false;
        setTimeout(() => {
          that.connectWebsocket();
        }, that.reconnectDelay);
        // Exponential backoff: increase delay for next attempt, up to 30 seconds
        that.reconnectDelay = Math.min(that.reconnectDelay * 2, 30000);
      };

      this.connection.onerror = function (error) {
        console.error("WebSocket error:", error);
        that.connection.close();
      };
    },
    startHeartbeat() {
      this.stopHeartbeat();
      this.heartbeatInterval = setInterval(() => {
        if (this.connection && this.connection.readyState === WebSocket.OPEN) {
          this.connection.send(JSON.stringify({type: "ping"}));
        }
      }, 30000); // Send ping every 30 seconds
    },
    stopHeartbeat() {
      if (this.heartbeatInterval) {
        clearInterval(this.heartbeatInterval);
        this.heartbeatInterval = null;
      }
    },
    getWeather() {
      fetch('http://' + this.myIotServer + '/weather');
    },
    checkInternet() {
      fetch('http://' + this.myIotServer + '/checkInternet');
    },
    showDetail(type, title, icon) {
      let data;
      if (type === 'house') data = this.houseData;
      if (type === 'solar') data = this.solarData;
      if (type === 'car1') data = this.car1Data;
      if (type === 'car2') data = this.car2Data;

      this.selectedPower = {
        type,
        title,
        icon,
        data
      };
    },
    closeDetail() {
      this.selectedPower = null;
    },
    updateClock() {
      const now = new Date();
      this.currentTime = now.toLocaleTimeString('pt-PT', { hour12: false, hour: '2-digit', minute: '2-digit' });
      const weekday = now.toLocaleDateString('pt-PT', { weekday: 'long' });
      const dayAndMonth = now.toLocaleDateString('pt-PT', { day: 'numeric', month: 'long' });
      this.currentDate = `${weekday.charAt(0).toUpperCase() + weekday.slice(1)}, ${dayAndMonth}`;
    },
    getEnergyConfig() {
      fetch('http://' + this.myIotServer + '/energyConfig')
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.json();
      })
      .then(data => {
        this.energyConfig = {
          ...this.energyConfig,
          ...data,
          // Ensure thresholds have default values if they are missing or null
          warningThreshold: data.warningThreshold ?? this.energyConfig.warningThreshold,
          dangerThreshold: data.dangerThreshold ?? this.energyConfig.dangerThreshold
        };
        window.localStorage.setItem("energyConfig", JSON.stringify(this.energyConfig));
        console.log('Energy config fetched successfully');
      })
      .catch(error => {
        console.error('Error fetching energy config:', error);
      });
    },
    getTotalPowerCurrentMonth(measureType) {
      return fetch('http://' + this.myIotServer + '/totalPowerCurrentMonth/' + measureType)
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.json();
      })
      .then(data => {
        const row = data?.dataset?.[0] ?? [0, 0];
        return {
          Month: Number(row[0]) || 0,
          MonthPrice: Number(row[1]) || 0
        };
      })
      .catch(error => {
        console.error('Error fetching total power for ' + measureType, error);
        return {Month: 0, MonthPrice: 0};
      });
    },
    updateMonthTotals() {
      if (!this.showTotalMonth) return;
      const measures = [
        {measureType: 'house', dataKey: 'houseData'},
        {measureType: 'solar', dataKey: 'solarData'},
        {measureType: 'car1', dataKey: 'car1Data'},
        {measureType: 'car2', dataKey: 'car2Data'}
      ];
      measures.forEach(({measureType, dataKey}) => {
        this.getTotalPowerCurrentMonth(measureType).then(totals => {
          this[dataKey] = {...this[dataKey], ...totals};
          if (this.selectedPower && this.selectedPower.type === measureType) {
            this.selectedPower.data = this[dataKey];
          }
        });
      });
    }
  },
  // Lifecycle hooks are called at different stages
  // of a component's lifecycle.
  // This function will be called when the component is mounted.
  mounted() {
    if (window.localStorage.getItem("myIotServer")) {
      this.myIotServer = window.localStorage.getItem("myIotServer");
    }
    if (window.localStorage.getItem("showHouse")) {
      this.showHouse = window.localStorage.getItem("showHouse") === 'true';
    }
    if (window.localStorage.getItem("showSolar")) {
      this.showSolar = window.localStorage.getItem("showSolar") === 'true';
    }
    if (window.localStorage.getItem("showCar1")) {
      this.showCar1 = window.localStorage.getItem("showCar1") === 'true';
    }
    if (window.localStorage.getItem("showCar2")) {
      this.showCar2 = window.localStorage.getItem("showCar2") === 'true';
    }
    if (window.localStorage.getItem("showWeather")) {
      this.showWeather = window.localStorage.getItem("showWeather") === 'true';
    }
    if (window.localStorage.getItem("showClock")) {
      this.showClock = window.localStorage.getItem("showClock") === 'true';
    }
    if (window.localStorage.getItem("showTotalToday")) {
      this.showTotalToday = window.localStorage.getItem("showTotalToday") === 'true';
    }
    if (window.localStorage.getItem("showTotalMonth")) {
      this.showTotalMonth = window.localStorage.getItem("showTotalMonth") === 'true';
    }
    if (window.localStorage.getItem("showTotal")) {
      this.showTotal = window.localStorage.getItem("showTotal") === 'true';
    }
    if (window.localStorage.getItem("energyConfig")) {
      try {
        const storedConfig = JSON.parse(window.localStorage.getItem("energyConfig"));
        this.energyConfig = {
          ...this.energyConfig,
          ...storedConfig,
          // Ensure thresholds have default values if they are missing or null
          warningThreshold: storedConfig.warningThreshold ?? this.energyConfig.warningThreshold,
          dangerThreshold: storedConfig.dangerThreshold ?? this.energyConfig.dangerThreshold
        };
      } catch (e) {
        console.error("Error parsing energyConfig from localStorage", e);
      }
    }
    this.updateClock();
    this.clockInterval = setInterval(this.updateClock, 10000);
    this.connectWebsocket();
    this.getEnergyConfig();
    if (this.showTotalMonth) {
      this.updateMonthTotals();
      this.monthTotalsInterval = setInterval(this.updateMonthTotals, 5 * 60 * 1000);
    }
    //this.getWeather();
    //this.checkInternet();
  },
  unmounted() {
    if (this.connection) {
      this.connection.onclose = null;
      this.connection.close();
    }
    if (this.clockInterval) {
      clearInterval(this.clockInterval);
    }
    if (this.monthTotalsInterval) {
      clearInterval(this.monthTotalsInterval);
    }
    this.stopHeartbeat();
  }
}
</script>

<template>
  <div class="vh-100 vh-100 m-0 text-light rounded-5 d-flex flex-column justify-content-between overflow-hidden" :class="mainGlowClass">

    <!-- Top Hero Section: Clock & Weather -->
    <div class="top-hero-section d-flex flex-column align-items-center justify-content-center pt-3 pb-2 px-3" v-if="(showClock || showWeather) && !selectedPower">
      
      <!-- Clock Widget -->
      <div class="clock-widget text-center" v-if="showClock">
        <h1 class="clock-display mb-0">{{ currentTime }}</h1>
        <div class="clock-date d-flex align-items-center justify-content-center gap-1.5 mt-1" v-if="currentDate">
          <i class="bi bi-calendar3 date-icon"></i>
          <span class="mx-2 date-text text-uppercase">{{ currentDate }}</span>
        </div>
      </div>

      <!-- Weather Widget (No Card, Increased Font Size) -->
      <div class="weather-widget-wrapper mt-2" v-if="showWeather">
        <div class="weather-display d-flex align-items-center justify-content-center gap-4 flex-wrap">
          
          <!-- Weather Condition & Icon -->
          <div class="weather-condition-group d-flex align-items-center gap-2" v-if="weatherData?.description || weatherData?.icon">
            <span class="weather-condition-text text-capitalize fw-semibold text-light" v-if="weatherData?.description">
              {{ weatherData.description }}
            </span>
          </div>

          <!-- Weather Metrics (Temperature & Humidity) -->
          <div class="weather-metrics-group d-flex align-items-center gap-4">
            <!-- Temperature -->
            <div class="weather-metric-item d-flex align-items-center gap-1.5" title="Temperatura">
              <i class="bi bi-thermometer-half text-warning weather-metric-icon"></i>
              <span class="weather-metric-num fw-bold text-light">{{ (weatherData?.temp ?? 0).toFixed(0) }}</span>
              <span class="weather-metric-unit text-warning">°C</span>
            </div>

            <!-- Humidity -->
            <div class="weather-metric-item d-flex align-items-center gap-1.5" title="Humidade">
              <i class="bi bi-droplet-fill text-info weather-metric-icon"></i>
              <span class="weather-metric-num fw-bold text-light">{{ weatherData?.humidity ?? 0 }}</span>
              <span class="weather-metric-unit text-info">%</span>
            </div>
          </div>

        </div>
      </div>

    </div>

    <div class="flex-fill d-flex justify-content-center align-content-center " v-if="!selectedPower">

      <PowerStatus 
          type="house"
          title="Rede"  
          title-icon="bi-lightning-charge-fill" 
          :data="houseData" 
          v-if="showHouse" 
          @show-detail="showDetail('house', 'Rede', 'bi-lightning-charge-fill')"
          :warning-threshold="energyConfig.warningThreshold"
          :danger-threshold="energyConfig.dangerThreshold"
          :contracted-power="energyConfig.contractedPowerKw * 1000"
          :show-total-today="showTotalToday"
          :show-total-month="showTotalMonth"
          :show-total="showTotal"
      />
      <PowerStatus 
          type="solar" 
          title="Solar" 
          title-icon="bi-brightness-high-fill" 
          :data="solarData" 
          v-if="showSolar" 
          @show-detail="showDetail('solar', 'Solar', 'bi-brightness-high-fill')" 
          :show-total-today="showTotalToday" 
          :show-total-month="showTotalMonth" 
          :show-total="showTotal"
      />
      <PowerStatus 
          type="car1" 
          title="BEV" 
          title-icon="bi-ev-front" 
          :data="car1Data"  
          v-if="showCar1" 
          @show-detail="showDetail('car1', 'BEV', 'bi-ev-front')" 
          :show-total-today="showTotalToday" 
          :show-total-month="showTotalMonth" 
          :show-total="showTotal"
      />
      <PowerStatus 
          type="car2" 
          title="BEV2" 
          title-icon="bi-ev-front" 
          :data="car2Data"  
          v-if="showCar2" 
          @show-detail="showDetail('car2', 'BEV2', 'bi-ev-front')" 
          :show-total-today="showTotalToday" 
          :show-total-month="showTotalMonth" 
          :show-total="showTotal"
      />

    </div>

    <PowerDetail
        v-else
        :type="selectedPower.type"
        :title="selectedPower.title"
        :title-icon="selectedPower.icon"
        :data="selectedPower.data"
        :server="myIotServer"
        :warning-threshold="selectedPower.type === 'house' ? energyConfig.warningThreshold : 0"
        :danger-threshold="selectedPower.type === 'house' ? energyConfig.dangerThreshold : 0"
        :contracted-power="selectedPower.type === 'house' ? energyConfig.contractedPowerKw * 1000 : 0"
        @close="closeDetail"
    />

    <div class="m-0 py-3 px-4 d-flex justify-content-between align-items-center rounded-top-4"
         style="font-size: 1.4rem;">
      <div class="d-flex gap-4 align-items-center">
        <!-- Simplified main configuration button -->
        <button type="button" class="btn btn-config-simple d-flex align-items-center gap-2" data-bs-toggle="modal" data-bs-target="#exampleModal">
          <i class="bi bi-gear-fill config-btn-icon"></i>
          <span class="config-btn-text">Definições</span>
        </button>
      </div>


      <div class="d-flex gap-4 align-items-center">

        <div class="d-flex align-items-center">

          <span class="text-light mx-2">Internet</span>
          <i :class="(internetCheck?.online ?? false) ? 'text-success':'text-danger blink-2'"
             class="bi bi-check-circle-fill"></i>

        </div>
      </div>
    </div>

    <!-- Modal -->
    <div class="modal fade text-dark" id="exampleModal" tabindex="-1" aria-labelledby="exampleModalLabel"
         aria-hidden="true">
      <div class="modal-dialog modal-lg">
        <div class="modal-content border-0 shadow-lg rounded-4">
          <div class="modal-header border-bottom-0 pt-4 px-4">
            <h5 class="modal-title fw-bold" id="exampleModalLabel">Settings & Configuration</h5>
            <button type="button" class="btn-close custom-btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="modal-body px-4 pb-4">

            <ul class="nav nav-pills mb-4 bg-light p-1 rounded-3 custom-nav-pills" id="configTabs" role="tablist">
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link active w-100 rounded-3 custom-tab-btn" id="general-tab" data-bs-toggle="tab" data-bs-target="#general" type="button" role="tab" aria-controls="general" aria-selected="true">General</button>
              </li>
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link w-100 rounded-3 custom-tab-btn" id="energy-tab" data-bs-toggle="tab" data-bs-target="#energy" type="button" role="tab" aria-controls="energy" aria-selected="false">Energy</button>
              </li>
            </ul>

            <div class="tab-content" id="configTabsContent">
              <div class="tab-pane fade show active" id="general" role="tabpanel" aria-labelledby="general-tab">
                <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Server Configuration</h6>
                  <div class="mb-2">
                    <label for="myIotServerInput" class="form-label fw-semibold">Zine IoT Server Address</label>
                    <div class="input-group">
                      <input type="text" class="form-control form-control-lg border-end-0" id="myIotServerInput"
                             placeholder="ws://your-server-address" v-model="myIotServer">
                      <button class="btn btn-apply px-4 fw-semibold" type="button" @click="connectWebsocket()">Apply</button>
                    </div>
                    <div class="mt-2 small d-flex align-items-center">
                      <span class="me-2">Connection Status:</span>
                      <span :class="myIotServerConnected ? 'text-success':'text-danger'" class="fw-bold">
                        {{ myIotServerConnected ? 'Connected' : 'Disconnected' }}
                        <i :class="myIotServerConnected ? 'bi-check-circle-fill' : 'bi-exclamation-circle-fill'" class="bi ms-1"></i>
                      </span>
                    </div>
                  </div>
                </div>

                <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Thresholds</h6>
                  <div class="row g-3">
                    <div class="col-md-6 mb-3">
                      <label for="warningThreshold" class="form-label fw-semibold text-warning">Warning Threshold (%)</label>
                      <input type="number" class="form-control form-control-lg" id="warningThreshold" v-model.number="energyConfig.warningThreshold" @change="saveConfig">
                    </div>
                    <div class="col-md-6 mb-3">
                      <label for="dangerThreshold" class="form-label fw-semibold text-danger">Danger Threshold (%)</label>
                      <input type="number" class="form-control form-control-lg" id="dangerThreshold" v-model.number="energyConfig.dangerThreshold" @change="saveConfig">
                    </div>
                  </div>
                </div>

                <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Interface Visibility</h6>
                  <div class="row g-3">
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showHouse">House Power</label>
                          <div class="small text-muted font-monospace">myiot/house/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showHouse" v-model="showHouse">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showSolar">Solar Power</label>
                          <div class="small text-muted font-monospace">myiot/solar/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showSolar" v-model="showSolar">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showCar1">Car 1 Power</label>
                          <div class="small text-muted font-monospace">myiot/car1/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showCar1" v-model="showCar1">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showCar2">Car 2 Power</label>
                          <div class="small text-muted font-monospace">myiot/car2/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showCar2" v-model="showCar2">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showWeather">Weather</label>
                          <div class="small text-muted font-monospace">top-weather-div</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showWeather" v-model="showWeather">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showClock">Clock</label>
                          <div class="small text-muted font-monospace">top-clock-div</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showClock" v-model="showClock">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showTotalToday">Total Hoje</label>
                          <div class="small text-muted font-monospace">PowerStatus/TotalToday</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showTotalToday" v-model="showTotalToday">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showTotalMonth">Total Mês</label>
                          <div class="small text-muted font-monospace">PowerStatus/TotalMonth</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showTotalMonth" v-model="showTotalMonth">
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="form-check form-switch p-3 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showTotal">Total (Global)</label>
                          <div class="small text-muted font-monospace">PowerStatus/Total</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showTotal" v-model="showTotal">
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="tab-pane fade" id="energy" role="tabpanel" aria-labelledby="energy-tab">
                <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Billing Cycle</h6>
                  <div class="btn-group w-100 p-1 bg-white rounded-3 shadow-sm custom-btn-group" role="group">
                    <input type="radio" class="btn-check" name="billingCycle" id="cycleSimple" :value="0" v-model="energyConfig.billingCycle">
                    <label class="btn btn-cycle-option border-0 rounded-2" for="cycleSimple">Simple</label>

                    <input type="radio" class="btn-check" name="billingCycle" id="cycleBiHourly" :value="1" v-model="energyConfig.billingCycle">
                    <label class="btn btn-cycle-option border-0 rounded-2" for="cycleBiHourly">Bi-hourly</label>

                    <input type="radio" class="btn-check" name="billingCycle" id="cycleTriHourly" :value="2" v-model="energyConfig.billingCycle">
                    <label class="btn btn-cycle-option border-0 rounded-2" for="cycleTriHourly">Tri-hourly</label>
                  </div>
                </div>

                <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Energy Pricing (EUR/kWh)</h6>
                  <div class="row g-3 mb-3">
                    <div class="col" v-if="energyConfig.billingCycle === 2 || energyConfig.billingCycle === 1 || energyConfig.billingCycle === 0">
                      <label class="form-label small fw-medium">{{ energyConfig.billingCycle === 0 ? 'Base Price' : 'Peak Rate' }}</label>
                      <input type="number" step="0.0001" class="form-control" v-model.number="energyConfig.energyPriceKwh.peak">
                    </div>
                    <div class="col" v-if="energyConfig.billingCycle === 2 || energyConfig.billingCycle === 1">
                      <label class="form-label small fw-medium">Off-Peak Rate</label>
                      <input type="number" step="0.0001" class="form-control" v-model.number="energyConfig.energyPriceKwh.offPeak">
                    </div>
                    <div class="col" v-if="energyConfig.billingCycle === 2">
                      <label class="form-label small fw-medium">Shoulder Rate</label>
                      <input type="number" step="0.0001" class="form-control" v-model.number="energyConfig.energyPriceKwh.shoulder">
                    </div>
                  </div>

                  <div class="row g-3">
                    <div class="col-md-6">
                      <label class="form-label small fw-medium">Grid Access Fee</label>
                      <div class="input-group">
                        <input type="number" step="0.0001" class="form-control" v-model.number="energyConfig.gridAccessKwh">
                        <span class="input-group-text small">kWh</span>
                      </div>
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-medium">Contracted Power</label>
                      <div class="input-group">
                        <input type="number" step="0.1" class="form-control" v-model.number="energyConfig.contractedPowerKw" @change="saveConfig">
                        <span class="input-group-text small">kW</span>
                      </div>
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-medium">Price per kW Day</label>
                      <input type="number" step="0.0001" class="form-control" v-model.number="energyConfig.pricePerKwDay">
                    </div>
                    <div class="col-md-6">
                      <label class="form-label small fw-medium">IEC Tax</label>
                      <div class="input-group">
                        <input type="number" step="0.0001" class="form-control" v-model.number="energyConfig.iecTaxKwh">
                        <span class="input-group-text small">kWh</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="row g-3 mb-4">
                  <div class="col-md-6">
                    <div class="card border-0 bg-light rounded-3 p-3 h-100">
                      <h6 class="mb-3 fw-bold text-muted text-uppercase small">Billing Period</h6>
                      <div class="row g-2">
                        <div class="col-6">
                          <label class="form-label small fw-medium">Days</label>
                          <input type="number" class="form-control" v-model.number="energyConfig.billingDays">
                        </div>
                        <div class="col-6">
                          <label class="form-label small fw-medium">Start Day</label>
                          <input type="number" class="form-control" v-model.number="energyConfig.billingDateDay">
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="col-md-6">
                    <div class="card border-0 bg-light rounded-3 p-3 h-100">
                      <h6 class="mb-3 fw-bold text-muted text-uppercase small">Fixed Fees (Monthly)</h6>
                      <div class="row g-2">
                        <div class="col-6">
                          <label class="form-label small fw-medium">Audiovisual</label>
                          <input type="number" step="0.01" class="form-control" v-model.number="energyConfig.fixedCosts.audiovisualFee">
                        </div>
                        <div class="col-6">
                          <label class="form-label small fw-medium">DGEG</label>
                          <input type="number" step="0.01" class="form-control" v-model.number="energyConfig.fixedCosts.dgegFee">
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="card border-0 bg-light rounded-3 p-3">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">VAT Configuration</h6>
                  <div class="form-check form-switch mb-3 bg-white p-3 rounded-3 shadow-sm d-inline-flex align-items-center mx-1">
                    <input class="form-check-input ms-0 me-3" type="checkbox" id="useReducedVat" v-model="energyConfig.vat.useReduced">
                    <label class="form-check-label fw-medium" for="useReducedVat">Enable Reduced VAT Rate</label>
                  </div>

                  <div class="row g-3">
                    <div class="col-md-4">
                      <label class="form-label small fw-medium">Standard Rate (%)</label>
                      <input type="number" step="0.01" class="form-control" v-model.number="energyConfig.vat.rate">
                    </div>
                    <div class="col-md-4" v-if="energyConfig.vat.useReduced">
                      <label class="form-label small fw-medium">Reduced Rate (%)</label>
                      <input type="number" step="0.01" class="form-control" v-model.number="energyConfig.vat.reducedRate">
                    </div>
                    <div class="col-md-4" v-if="energyConfig.vat.useReduced">
                      <label class="form-label small fw-medium">Threshold (kWh)</label>
                      <input type="number" class="form-control" v-model.number="energyConfig.vat.reducedRateKwh">
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
          <div class="modal-footer border-top-0 px-4 pb-4 gap-2">
            <button type="button" class="btn btn-modal-cancel px-4 py-2 fw-semibold" data-bs-dismiss="modal">Cancel</button>
            <button type="button" class="btn btn-modal-save px-4 py-2 fw-semibold" data-bs-dismiss="modal" @click="saveConfig()">
              Save Configuration
            </button>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<style>
/* GLOBAL STYLES */
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,200..800;1,200..800&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Chivo+Mono:ital,wght@0,100..900;1,100..900&display=swap');

body {
    font-family: 'Plus Jakarta Sans', sans-serif !important;
    background: #000000 !important;
    color: #ffffff !important;
}

/* TEXT COLORS */
.text-blue {
    color: #2563eb;
}

.text-gray {
    color: #64748b;
}

.text-white {
    color: white;
}

/* BACKGROUNDS */
.bg-blue {
    background: #2563eb;
}

.bg-dark {
    background: #080d2c;
}

.bg-gradient-blue {
    background: linear-gradient(326deg, #080d2c 7.97%, #151e41 97.66%);

}

.bg-gradient-dark-2 {
    background: linear-gradient(180deg, #0d143c 0%, #080d2c 100%);
}

.bg-main-glow {
    background: radial-gradient(ellipse at top, rgba(92, 156, 255, 0.2) 0%, rgba(5, 8, 28, 0) 100%),
                linear-gradient(180deg, #080d2c 0%, #05081c 100%);
    transition: background 1s ease;
}

.bg-main-glow-warning {
    background: radial-gradient(ellipse at top, rgba(255, 218, 106, 0.4) 0%, rgba(5, 8, 28, 0) 100%),
                linear-gradient(180deg, #332b00 0%, #05081c 100%);
    transition: background 1s ease;
}

.bg-main-glow-danger {
    background: radial-gradient(ellipse at top, rgba(220, 53, 69, 0.4) 0%, rgba(5, 8, 28, 0) 100%),
                linear-gradient(180deg, #3c0d0d 0%, #05081c 100%);
    transition: background 1s ease;
}

.bg-gradient-dark {
    background: linear-gradient(135deg, #0d143c, #080d2c);
}

.bg-cyan-gradient {
    background: linear-gradient(325deg, #5c9cff 16.5%, #4a8cf0 80.24%) !important;
    border: none !important;
    color: white !important;
}

.lucien-card {
  position: relative;
  padding: 1px;
  background: linear-gradient(180deg, rgba(92, 156, 255, 0.4) 0%, rgba(255, 255, 255, 0.02) 100%);
  border-radius: 1.5rem; /* Matches rounded-4 */
  overflow: hidden;
}

.lucien-card-inner {
  background: linear-gradient(180deg, #151e41 0%, #080d2c 100%);
  border-radius: calc(1.5rem - 1px);
  padding: 1.5rem;
  height: 100%;
}

.btn {
  border-radius: 0.75rem;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  font-weight: 600;
  user-select: none;
}

.btn:active {
  transform: scale(0.98);
}

.btn:focus-visible {
  outline: 2px solid #38bdf8;
  outline-offset: 2px;
}
</style>

<style scoped>
/* Simplified Main Configuration Button */
.btn-config-simple {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.12);
  color: #e2e8f0;
  padding: 0.45rem 1.1rem;
  border-radius: 0.75rem;
  font-weight: 600;
  font-size: 0.95rem;
  letter-spacing: -0.01em;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
  text-decoration: none;
}

.btn-config-simple:hover {
  background: rgba(56, 189, 248, 0.12);
  border-color: rgba(56, 189, 248, 0.4);
  color: #ffffff;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35), 0 0 12px rgba(56, 189, 248, 0.2);
  transform: translateY(-1px);
}

.btn-config-simple:active {
  transform: translateY(0) scale(0.98);
}

.config-btn-icon {
  color: #38bdf8;
  font-size: 1.15rem;
  transition: transform 0.3s ease, color 0.2s ease;
}

.btn-config-simple:hover .config-btn-icon {
  color: #7dd3fc;
  transform: rotate(30deg);
}

.config-btn-text {
  color: inherit;
  font-size: 0.95rem;
  font-weight: 600;
  line-height: 1;
}

/* Modal Buttons Styling */
.custom-btn-close {
  transition: transform 0.2s ease, opacity 0.2s ease;
  border-radius: 0.5rem;
  padding: 0.5rem;
}

.custom-btn-close:hover {
  transform: scale(1.1);
  opacity: 1;
}

/* Modal Nav Tab Buttons */
.custom-nav-pills {
  background: #f1f5f9 !important;
}

.custom-tab-btn {
  color: #64748b;
  font-weight: 600;
  font-size: 0.95rem;
  padding: 0.6rem 1rem;
  border: none;
  background: transparent;
  transition: all 0.2s ease;
}

.custom-tab-btn:hover:not(.active) {
  color: #1e293b;
  background: rgba(255, 255, 255, 0.5);
}

.custom-tab-btn.active {
  background: #ffffff !important;
  color: #0284c7 !important;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

/* Server Configuration Apply Button */
.btn-apply {
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
  color: #ffffff !important;
  border: none;
  border-radius: 0 0.5rem 0.5rem 0;
  padding: 0.6rem 1.25rem;
  font-size: 0.95rem;
  transition: all 0.2s ease;
}

.btn-apply:hover {
  background: linear-gradient(135deg, #0369a1 0%, #075985 100%);
  color: #ffffff !important;
  box-shadow: 0 4px 12px rgba(2, 132, 199, 0.25);
  transform: translateY(-1px);
}

.btn-apply:active {
  transform: translateY(0) scale(0.98);
}

/* Billing Cycle Segmented Control Buttons */
.btn-cycle-option {
  color: #64748b;
  font-weight: 600;
  font-size: 0.9rem;
  padding: 0.5rem 0.75rem;
  background: transparent;
  transition: all 0.2s ease;
}

.btn-cycle-option:hover {
  color: #0f172a;
  background: #f8fafc;
}

.btn-check:checked + .btn-cycle-option {
  background: #e0f2fe !important;
  color: #0369a1 !important;
  font-weight: 700;
  box-shadow: 0 2px 6px rgba(3, 105, 161, 0.12);
}

/* Modal Footer Action Buttons */
.btn-modal-cancel {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #475569;
  border-radius: 0.65rem;
  font-size: 0.95rem;
  transition: all 0.2s ease;
}

.btn-modal-cancel:hover {
  background: #e2e8f0;
  color: #1e293b;
  border-color: #cbd5e1;
}

.btn-modal-save {
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
  border: none;
  color: #ffffff;
  border-radius: 0.65rem;
  font-size: 0.95rem;
  box-shadow: 0 4px 12px rgba(2, 132, 199, 0.25);
  transition: all 0.2s ease;
}

.btn-modal-save:hover {
  background: linear-gradient(135deg, #0369a1 0%, #075985 100%);
  color: #ffffff;
  box-shadow: 0 6px 16px rgba(2, 132, 199, 0.35);
  transform: translateY(-1px);
}

.btn-modal-save:active {
  transform: translateY(0) scale(0.98);
}

.text-info {
  color: #5c9cff !important;
}

.text-monospace {
  font-family: "Chivo Mono", monospace;
  font-optical-sizing: auto;
  font-weight: 600;
  font-style: normal;
}

/* Top Hero Section: Clock & Weather */
.top-hero-section {
  position: relative;
  z-index: 10;
}

.clock-widget {
  line-height: 1;
}

.clock-display {
  font-size: 5rem;
  font-weight: 300;
  letter-spacing: normal;
  margin: 0;
  color: #f8fafc;
}

.clock-date {
  color: #94a3b8;
  font-size: 0.95rem;
  letter-spacing: 0.05em;
  font-weight: 500;
}

.date-icon {
  color: #38bdf8;
  font-size: 0.9rem;
}

.date-text {
  font-size: 0.9rem;
}

/* Weather Widget (Card removed, larger font size) */
.weather-widget-wrapper {
  margin-top: 0.5rem;
}

.weather-display {
  padding: 0.25rem 0.5rem;
}

.weather-icon-img {
  width: 2.2rem;
  height: 2.2rem;
  object-fit: contain;
}

.weather-icon-default {
  font-size: 1.75rem;
}

.weather-condition-text {
  font-size: 1.45rem;
  color: #f1f5f9;
}

.weather-metric-item {
  font-size: 1.45rem;
}

.weather-metric-icon {
  font-size: 1.55rem;
}

.weather-metric-num {
  font-size: 1.55rem;
  line-height: 1;
}

.weather-metric-unit {
  font-size: 1.25rem;
  font-weight: 600;
}

body, html, #app {
  background: #05081c !important;
}

.blink-1 {
  -webkit-animation: blink-1 5s infinite both;
  animation: blink-1 5s infinite both;
}

/* ----------------------------------------------
 * Generated by Animista on 2024-2-21 20:38:34
 * Licensed under FreeBSD License.
 * See http://animista.net/license for more info.
 * w: http://animista.net, t: @cssanimista
 * ---------------------------------------------- */

/**
 * ----------------------------------------
 * animation blink-1
 * ----------------------------------------
 */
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

.blink-2 {
  -webkit-animation: blink-2 3s infinite both;
  animation: blink-2 3s infinite both;
}

/* ----------------------------------------------
 * Generated by Animista on 2024-2-21 20:38:34
 * Licensed under FreeBSD License.
 * See http://animista.net/license for more info.
 * w: http://animista.net, t: @cssanimista
 * ---------------------------------------------- */

/**
 * ----------------------------------------
 * animation blink-1
 * ----------------------------------------
 */
@-webkit-keyframes blink-2 {
  0%,
  50%,
  100% {
    opacity: 1;
  }
  25%,
  75% {
    opacity: 0.3;
  }
}

@keyframes blink-2 {
  0%,
  50%,
  100% {
    opacity: 1;
  }
  25%,
  75% {
    opacity: 0.3;
  }
}
</style>
