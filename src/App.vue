<script xmlns="http://www.w3.org/1999/html">
import PowerStatus from "@/PowerStatus.vue";
import PowerDetail from "@/PowerDetail.vue";
import {testEvflowConnection} from "@/services/evflow.js";
import {isNightBlackout, PIXEL_SHIFT_INTERVAL_MS, pixelShiftTransform} from "@/services/screenProtection.js";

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
      nightBlackout: false,
      pixelShiftStep: 0,
      houseData: {Power: 0, Today: 0},
      solarData: {Power: 0, Today: 0},
      car1Data: {Power: 0, Today: 0},
      car2Data: {Power: 0, Today: 0},
      weatherData: {description: "", temp: 0, humidity: 0, icon: ""},
      selectedPower: null,
      reconnectDelay: 1000,
      isMockActive: false,
      mockSimulationInterval: null,
      isMockSimulating: false,
      mockNotification: null,
      mockNotificationTimeout: null,
      selectedBgGradient: 'default',
      bgGradients: [
        {
          id: 'default',
          name: 'Midnight Glow (Padrão)',
          badge: 'Default',
          description: 'Original deep blue glow with atmospheric night sky tones.',
          cssClass: 'bg-gradient-default',
          colors: ['#5c9cff', '#080d2c']
        },
        {
          id: 'cyber-violet',
          name: 'Cyber Violet',
          badge: 'Neon',
          description: 'Electric violet and magenta neon glow with deep amethyst undertones.',
          cssClass: 'bg-gradient-cyber-violet',
          colors: ['#a855f7', '#130a2a']
        },
        {
          id: 'christmas',
          name: 'Christmas Festive',
          badge: 'Holiday',
          description: 'Festive holiday glow with rich crimson red, pine green, and warm golden accents.',
          cssClass: 'bg-gradient-christmas',
          colors: ['#ef4444', '#10b981', '#f59e0b']
        }
      ],
      integrationsConfig: [
        {integrationType: 'evflow', config: {apiKey: ""}}
      ],
      showEvflowKey: false,
      evflowTesting: false,
      evflowStatus: null,
      mockCustom: {
        housePower: 2450,
        solarPower: 3820,
        car1Power: 2300,
        car2Power: 0,
        temp: 24,
        humidity: 48,
        weatherDesc: "Ensolarado"
      },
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
    selectedBgGradient(newVal) {
      this.saveConfig();
    }
  },
  computed: {
    evflowConfig() {
      return this.integrationsConfig.find(i => i.integrationType === 'evflow')?.config ?? {apiKey: ""};
    },
    currentBgClass() {
      const gradient = this.bgGradients?.find(g => g.id === this.selectedBgGradient);
      return gradient ? gradient.cssClass : 'bg-gradient-default';
    },
    pixelShiftStyle() {
      return {'--pixel-shift': pixelShiftTransform(this.pixelShiftStep)};
    }
  },
  methods: {
    setBgGradient(gradientId) {
      this.selectedBgGradient = gradientId;
      this.saveConfig();
    },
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
      window.localStorage.setItem("selectedBgGradient", this.selectedBgGradient);
      window.localStorage.setItem("energyConfig", JSON.stringify(this.energyConfig));
      window.localStorage.setItem("integrationsConfig", JSON.stringify(this.integrationsConfig));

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

      this.putIntegrationsConfig();
    },
    // Merges a list of integration configs received from storage/server with the defaults,
    // so that every known integrationType is always present.
    normalizeIntegrationsConfig(list) {
      const incoming = Array.isArray(list) ? list : [];
      const defaults = [
        {integrationType: 'evflow', config: {apiKey: ""}}
      ];
      const known = defaults.map(def => {
        const found = incoming.find(i => i?.integrationType === def.integrationType);
        return {
          integrationType: def.integrationType,
          config: {...def.config, ...(found?.config || {})}
        };
      });
      const unknown = incoming.filter(i => i?.integrationType && !defaults.some(def => def.integrationType === i.integrationType));
      return [...known, ...unknown];
    },
    getIntegrationsConfig() {
      fetch('http://' + this.myIotServer + '/integrations')
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.json();
      })
      .then(data => {
        this.integrationsConfig = this.normalizeIntegrationsConfig(data);
        window.localStorage.setItem("integrationsConfig", JSON.stringify(this.integrationsConfig));
        console.log('Integrations config fetched successfully');
      })
      .catch(error => {
        console.error('Error fetching integrations config:', error);
      });
    },
    putIntegrationsConfig() {
      fetch('http://' + this.myIotServer + '/integrations', {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(this.integrationsConfig),
      })
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        console.log('Integrations config updated successfully');
      })
      .catch(error => {
        console.error('Error updating integrations config:', error);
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
        } catch (e) {
          console.error("Error parsing WebSocket message", e);
        }
      };

      this.connection.onopen = function (event) {
        console.log("Successfully connected to the WebSocket server");
        that.getWeather();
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
      this.nightBlackout = isNightBlackout(now);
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
    },
    async testEvflow() {
      this.evflowTesting = true;
      this.evflowStatus = null;
      try {
        this.evflowStatus = await testEvflowConnection(this.evflowConfig.apiKey);
      } catch (e) {
        this.evflowStatus = {ok: false, message: "Connection failed: " + e.message};
      } finally {
        this.evflowTesting = false;
      }
    },
    showMockAlert(message, type = 'success') {
      this.mockNotification = { message, type };
      if (this.mockNotificationTimeout) clearTimeout(this.mockNotificationTimeout);
      this.mockNotificationTimeout = setTimeout(() => {
        this.mockNotification = null;
      }, 4000);
    },
    loadMockData(scenario = 'default') {
      let houseP = 2450, solarP = 3820, car1P = 2300, car2P = 0;
      let weatherDesc = "Ensolarado", temp = 24, humidity = 45, icon = "01d";
      let houseToday = 14.82, houseMonth = 342, houseTotal = 12450;
      let solarToday = 22.45, solarMonth = 480, solarTotal = 18920;
      let car1Today = 18.20, car1Month = 210, car1Total = 4320;
      let car2Today = 0, car2Month = 95, car2Total = 2150;

      if (scenario === 'solar') {
        houseP = 1650; solarP = 4600; car1P = 1800; car2P = 0;
        weatherDesc = "Céu Limpo & Sol"; temp = 26; humidity = 38; icon = "01d";
        houseToday = 11.20; solarToday = 29.80; car1Today = 14.50;
      } else if (scenario === 'peak') {
        const contractedW = (this.energyConfig?.contractedPowerKw || 6.9) * 1000;
        houseP = Math.round(contractedW * 0.94);
        solarP = 0; car1P = 3600; car2P = 0;
        weatherDesc = "Noite Limpa"; temp = 15; humidity = 70; icon = "01n";
        houseToday = 26.40; solarToday = 8.10; car1Today = 22.40;
      } else if (scenario === 'ev') {
        houseP = 1850; solarP = 850; car1P = 7400; car2P = 3700;
        weatherDesc = "Parcialmente Nublado"; temp = 19; humidity = 55; icon = "02d";
        houseToday = 19.50; solarToday = 12.30; car1Today = 38.60; car2Today = 24.10;
      }

      const rate = this.energyConfig?.energyPriceKwh?.peak || 0.15;

      this.houseData = {
        Power: houseP,
        Today: houseToday,
        TodayPrice: Number((houseToday * rate).toFixed(2)),
        Month: houseMonth,
        MonthPrice: Number((houseMonth * rate).toFixed(2)),
        Total: houseTotal,
        TotalPrice: Number((houseTotal * rate).toFixed(2))
      };

      this.solarData = {
        Power: solarP,
        Today: solarToday,
        TodayPrice: Number((solarToday * rate).toFixed(2)),
        Month: solarMonth,
        MonthPrice: Number((solarMonth * rate).toFixed(2)),
        Total: solarTotal,
        TotalPrice: Number((solarTotal * rate).toFixed(2))
      };

      this.car1Data = {
        Power: car1P,
        Today: car1Today,
        TodayPrice: Number((car1Today * rate).toFixed(2)),
        Month: car1Month,
        MonthPrice: Number((car1Month * rate).toFixed(2)),
        Total: car1Total,
        TotalPrice: Number((car1Total * rate).toFixed(2))
      };

      this.car2Data = {
        Power: car2P,
        Today: car2Today,
        TodayPrice: Number((car2Today * rate).toFixed(2)),
        Month: car2Month,
        MonthPrice: Number((car2Month * rate).toFixed(2)),
        Total: car2Total,
        TotalPrice: Number((car2Total * rate).toFixed(2))
      };

      this.weatherData = {
        description: weatherDesc,
        temp: temp,
        humidity: humidity,
        icon: icon
      };

      this.myIotServerConnected = true;
      this.isMockActive = true;

      // Ensure components are visible for testing
      this.showHouse = true;
      this.showSolar = true;
      this.showCar1 = true;
      if (scenario === 'ev') this.showCar2 = true;
      this.showWeather = true;
      this.showClock = true;
      this.showTotalToday = true;
      this.showTotalMonth = true;
      this.showTotal = true;

      if (this.selectedPower) {
        if (this.selectedPower.type === 'house') this.selectedPower.data = this.houseData;
        if (this.selectedPower.type === 'solar') this.selectedPower.data = this.solarData;
        if (this.selectedPower.type === 'car1') this.selectedPower.data = this.car1Data;
        if (this.selectedPower.type === 'car2') this.selectedPower.data = this.car2Data;
      }

      this.mockCustom = {
        housePower: houseP,
        solarPower: solarP,
        car1Power: car1P,
        car2Power: car2P,
        temp: temp,
        humidity: humidity,
        weatherDesc: weatherDesc
      };

      const scenarioName = scenario === 'solar' ? 'Autoconsumo Solar' : scenario === 'peak' ? 'Pico Noturno' : scenario === 'ev' ? 'Carregamento EV' : 'Geral';
      this.showMockAlert(`Dados mock aplicados com sucesso (${scenarioName}). Histórico e sessões simulados.`);
    },
    loadMockDetails(type) {
      this.isMockActive = true;
      if (type === 'graph') {
        this.showMockAlert('Histórico de consumo simulado ativado para todos os sensores.');
      } else if (type === 'sessions') {
        this.showMockAlert('Histórico de sessões de carregamento simulado ativado para BEV / BEV2.');
      }
    },
    applyCustomMock() {
      const hP = Number(this.mockCustom.housePower) || 0;
      const sP = Number(this.mockCustom.solarPower) || 0;
      const c1P = Number(this.mockCustom.car1Power) || 0;
      const c2P = Number(this.mockCustom.car2Power) || 0;

      this.houseData = { ...this.houseData, Power: hP };
      this.solarData = { ...this.solarData, Power: sP };
      this.car1Data = { ...this.car1Data, Power: c1P };
      this.car2Data = { ...this.car2Data, Power: c2P };

      this.weatherData = {
        ...this.weatherData,
        description: this.mockCustom.weatherDesc || 'Parcialmente Nublado',
        temp: Number(this.mockCustom.temp) || 20,
        humidity: Number(this.mockCustom.humidity) || 50
      };

      this.myIotServerConnected = true;
      this.isMockActive = true;

      if (this.selectedPower) {
        if (this.selectedPower.type === 'house') this.selectedPower.data = this.houseData;
        if (this.selectedPower.type === 'solar') this.selectedPower.data = this.solarData;
        if (this.selectedPower.type === 'car1') this.selectedPower.data = this.car1Data;
        if (this.selectedPower.type === 'car2') this.selectedPower.data = this.car2Data;
      }

      this.showMockAlert('Valores personalizados injetados nos sensores com sucesso.');
    },
    toggleMockSimulation() {
      if (this.isMockSimulating) {
        if (this.mockSimulationInterval) {
          clearInterval(this.mockSimulationInterval);
          this.mockSimulationInterval = null;
        }
        this.isMockSimulating = false;
        this.showMockAlert('Simulação em tempo real pausada.', 'info');
      } else {
        if ((this.houseData?.Power ?? 0) === 0 && (this.solarData?.Power ?? 0) === 0) {
          this.loadMockData('default');
        }
        this.isMockActive = true;
        this.isMockSimulating = true;
        this.mockSimulationInterval = setInterval(() => {
          const jitter = (val, maxDelta = 75) => {
            if (!val || val === 0) return 0;
            const delta = (Math.random() - 0.5) * 2 * maxDelta;
            return Math.max(0, Math.round(val + delta));
          };

          const newHouse = jitter(this.houseData.Power, 85);
          const newSolar = jitter(this.solarData.Power, 110);
          const newCar1 = jitter(this.car1Data.Power, 60);
          const newCar2 = jitter(this.car2Data.Power, 45);

          this.houseData = { ...this.houseData, Power: newHouse };
          this.solarData = { ...this.solarData, Power: newSolar };
          this.car1Data = { ...this.car1Data, Power: newCar1 };
          this.car2Data = { ...this.car2Data, Power: newCar2 };

          if (this.selectedPower) {
            if (this.selectedPower.type === 'house') this.selectedPower.data = this.houseData;
            if (this.selectedPower.type === 'solar') this.selectedPower.data = this.solarData;
            if (this.selectedPower.type === 'car1') this.selectedPower.data = this.car1Data;
            if (this.selectedPower.type === 'car2') this.selectedPower.data = this.car2Data;
          }
        }, 2500);

        this.showMockAlert('Simulação em tempo real iniciada! Os sensores oscilam a cada 2.5s.');
      }
    },
    resetMockData() {
      if (this.mockSimulationInterval) {
        clearInterval(this.mockSimulationInterval);
        this.mockSimulationInterval = null;
      }
      this.isMockSimulating = false;
      this.isMockActive = false;

      this.houseData = { Power: 0, Today: 0, TodayPrice: 0, Month: 0, MonthPrice: 0, Total: 0, TotalPrice: 0 };
      this.solarData = { Power: 0, Today: 0, TodayPrice: 0, Month: 0, MonthPrice: 0, Total: 0, TotalPrice: 0 };
      this.car1Data = { Power: 0, Today: 0, TodayPrice: 0, Month: 0, MonthPrice: 0, Total: 0, TotalPrice: 0 };
      this.car2Data = { Power: 0, Today: 0, TodayPrice: 0, Month: 0, MonthPrice: 0, Total: 0, TotalPrice: 0 };
      this.weatherData = { description: "", temp: 0, humidity: 0, icon: "" };

      if (this.selectedPower) {
        this.selectedPower.data = { Power: 0, Today: 0, TodayPrice: 0, Month: 0, MonthPrice: 0, Total: 0, TotalPrice: 0 };
      }

      this.showMockAlert('Dados reinicializados a zero.', 'info');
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
    if (window.localStorage.getItem("selectedBgGradient")) {
      const savedGradient = window.localStorage.getItem("selectedBgGradient");
      if (this.bgGradients.some(g => g.id === savedGradient)) {
        this.selectedBgGradient = savedGradient;
      }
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
    if (window.localStorage.getItem("integrationsConfig")) {
      try {
        this.integrationsConfig = this.normalizeIntegrationsConfig(JSON.parse(window.localStorage.getItem("integrationsConfig")));
      } catch (e) {
        console.error("Error parsing integrationsConfig from localStorage", e);
      }
    }
    this.updateClock();
    this.clockInterval = setInterval(this.updateClock, 10000);
    this.pixelShiftInterval = setInterval(() => this.pixelShiftStep++, PIXEL_SHIFT_INTERVAL_MS);
    this.connectWebsocket();
    this.getEnergyConfig();
    this.getIntegrationsConfig();
    if (this.showTotalMonth) {
      this.updateMonthTotals();
      this.monthTotalsInterval = setInterval(this.updateMonthTotals, 5 * 60 * 1000);
    }
    //this.getWeather();
  },
  unmounted() {
    if (this.connection) {
      this.connection.onclose = null;
      this.connection.close();
    }
    if (this.clockInterval) {
      clearInterval(this.clockInterval);
    }
    if (this.pixelShiftInterval) {
      clearInterval(this.pixelShiftInterval);
    }
    if (this.monthTotalsInterval) {
      clearInterval(this.monthTotalsInterval);
    }
    if (this.mockSimulationInterval) {
      clearInterval(this.mockSimulationInterval);
    }
    if (this.mockNotificationTimeout) {
      clearTimeout(this.mockNotificationTimeout);
    }
    this.stopHeartbeat();
  }
}
</script>

<template>
  <div class="vh-100 m-0 text-light d-flex flex-column justify-content-between overflow-hidden" :class="[currentBgClass, selectedPower ? 'rounded-0' : 'rounded-5']" :style="pixelShiftStyle">

    <!-- Night screen rest (burn-in protection) -->
    <div class="night-blackout" v-if="nightBlackout">
      <span>{{ currentTime }} · Ecrã em descanso durante 1 minuto para proteção contra queimaduras</span>
    </div>

    <!-- Top Hero Section: Clock & Weather -->
    <div class="top-hero-section pixel-shift d-flex flex-column align-items-center justify-content-center pt-3 pb-2 px-3" v-if="(showClock || showWeather) && !selectedPower">
      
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

    <div class="flex-fill pixel-shift d-flex justify-content-center align-content-center " v-if="!selectedPower">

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
        class="pixel-shift"
        :type="selectedPower.type"
        :title="selectedPower.title"
        :title-icon="selectedPower.icon"
        :data="selectedPower.data"
        :server="myIotServer"
        :warning-threshold="selectedPower.type === 'house' ? energyConfig.warningThreshold : 0"
        :danger-threshold="selectedPower.type === 'house' ? energyConfig.dangerThreshold : 0"
        :contracted-power="selectedPower.type === 'house' ? energyConfig.contractedPowerKw * 1000 : 0"
        :energy-price="energyConfig?.energyPriceKwh?.peak || 0.15"
        :is-mock-active="isMockActive"
        @close="closeDetail"
    />

    <div v-if="!selectedPower" class="pixel-shift m-0 py-3 px-4 d-flex justify-content-between align-items-center rounded-top-4"
         style="font-size: 1.4rem;">
      <div class="d-flex gap-4 align-items-center">
        <!-- Simplified main configuration button -->
        <button type="button" class="btn btn-config-simple d-flex align-items-center gap-2" data-bs-toggle="modal" data-bs-target="#exampleModal">
          <i class="bi bi-gear-fill config-btn-icon"></i>
          <span class="config-btn-text">Definições</span>
        </button>
      </div>

    </div>

    <!-- Modal -->
    <div class="modal fade text-dark" id="exampleModal" tabindex="-1" aria-labelledby="exampleModalLabel"
         aria-hidden="true">
      <div class="modal-dialog settings-modal">
        <div class="modal-content border-0 shadow-lg rounded-4">
          <div class="modal-header border-bottom-0 pt-4 px-4">
            <h5 class="modal-title fw-bold" id="exampleModalLabel">Settings & Configuration</h5>
            <button type="button" class="btn-close custom-btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="modal-body px-4 pb-4">

            <ul class="nav nav-pills mb-3 bg-light p-1 rounded-3 custom-nav-pills" id="configTabs" role="tablist">
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link active w-100 rounded-3 custom-tab-btn" id="general-tab" data-bs-toggle="tab" data-bs-target="#general" type="button" role="tab" aria-controls="general" aria-selected="true">General</button>
              </li>
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link w-100 rounded-3 custom-tab-btn" id="energy-tab" data-bs-toggle="tab" data-bs-target="#energy" type="button" role="tab" aria-controls="energy" aria-selected="false">Energy</button>
              </li>
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link w-100 rounded-3 custom-tab-btn" id="theme-tab" data-bs-toggle="tab" data-bs-target="#theme" type="button" role="tab" aria-controls="theme" aria-selected="false">
                  <i class="bi bi-palette-fill me-1"></i> Theme
                </button>
              </li>
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link w-100 rounded-3 custom-tab-btn" id="mock-tab" data-bs-toggle="tab" data-bs-target="#mock" type="button" role="tab" aria-controls="mock" aria-selected="false">
                  <i class="bi bi-database-fill-gear me-1"></i> Mock Data
                </button>
              </li>
              <li class="nav-item flex-fill" role="presentation">
                <button class="nav-link w-100 rounded-3 custom-tab-btn" id="integrations-tab" data-bs-toggle="tab" data-bs-target="#integrations" type="button" role="tab" aria-controls="integrations" aria-selected="false">
                  <i class="bi bi-plug-fill me-1"></i> Integrations
                </button>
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
                    <div class="col-6">
                      <label for="warningThreshold" class="form-label fw-semibold text-warning">Warning Threshold (%)</label>
                      <input type="number" class="form-control form-control-lg" id="warningThreshold" v-model.number="energyConfig.warningThreshold" @change="saveConfig">
                    </div>
                    <div class="col-6">
                      <label for="dangerThreshold" class="form-label fw-semibold text-danger">Danger Threshold (%)</label>
                      <input type="number" class="form-control form-control-lg" id="dangerThreshold" v-model.number="energyConfig.dangerThreshold" @change="saveConfig">
                    </div>
                  </div>
                </div>

                <div class="card border-0 bg-light rounded-3 p-3 mb-4 settings-span">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Interface Visibility</h6>
                  <div class="row g-3">
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showHouse">House Power</label>
                          <div class="small text-muted font-monospace">myiot/house/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showHouse" v-model="showHouse">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showSolar">Solar Power</label>
                          <div class="small text-muted font-monospace">myiot/solar/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showSolar" v-model="showSolar">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showCar1">Car 1 Power</label>
                          <div class="small text-muted font-monospace">myiot/car1/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showCar1" v-model="showCar1">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showCar2">Car 2 Power</label>
                          <div class="small text-muted font-monospace">myiot/car2/power</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showCar2" v-model="showCar2">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showWeather">Weather</label>
                          <div class="small text-muted font-monospace">top-weather-div</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showWeather" v-model="showWeather">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showClock">Clock</label>
                          <div class="small text-muted font-monospace">top-clock-div</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showClock" v-model="showClock">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showTotalToday">Total Hoje</label>
                          <div class="small text-muted font-monospace">PowerStatus/TotalToday</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showTotalToday" v-model="showTotalToday">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
                        <div>
                          <label class="form-check-label fw-medium" for="showTotalMonth">Total Mês</label>
                          <div class="small text-muted font-monospace">PowerStatus/TotalMonth</div>
                        </div>
                        <input class="form-check-input ms-0" type="checkbox" id="showTotalMonth" v-model="showTotalMonth">
                      </div>
                    </div>
                    <div class="col-md-6 col-lg-4">
                      <div class="form-check form-switch px-3 py-2 bg-white rounded-3 shadow-sm d-flex align-items-center justify-content-between">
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

              <!-- Theme Tab Pane -->
              <div class="tab-pane fade" id="theme" role="tabpanel" aria-labelledby="theme-tab">
                
                <!-- Submenu Navigation -->
                <ul class="nav nav-pills mb-3 gap-2 pb-2 border-bottom border-light-subtle" id="themeSubTabs" role="tablist">
                  <li class="nav-item" role="presentation">
                    <button class="nav-link active rounded-pill px-3 py-1.5 fw-semibold d-flex align-items-center gap-1.5 theme-subtab-btn" id="theme-bg-tab" data-bs-toggle="pill" data-bs-target="#theme-bg" type="button" role="tab" aria-controls="theme-bg" aria-selected="true">
                      <i class="bi bi-image-fill"></i>
                      <span>Background</span>
                    </button>
                  </li>
                </ul>

                <!-- Submenu Content -->
                <div class="tab-content" id="themeSubTabsContent">
                  <!-- Background Submenu Pane -->
                  <div class="tab-pane fade show active" id="theme-bg" role="tabpanel" aria-labelledby="theme-bg-tab">
                    <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                      <div class="d-flex align-items-center justify-content-between flex-wrap gap-2">
                        <div>
                          <h6 class="mb-1 fw-bold text-muted text-uppercase small">Fundo & Gradientes</h6>
                          <div class="small text-muted">Escolha um gradiente de fundo para o dashboard. A seleção é guardada automaticamente.</div>
                        </div>
                        <div class="badge bg-primary bg-opacity-10 text-primary px-3 py-1.5 rounded-pill fw-semibold">
                          <i class="bi bi-palette-fill me-1"></i> {{ bgGradients.find(g => g.id === selectedBgGradient)?.name || 'Default' }}
                        </div>
                      </div>
                    </div>

                    <div class="row g-3">
                      <div class="col-lg-4 col-md-6 col-12" v-for="gradient in bgGradients" :key="gradient.id">
                        <div 
                          class="gradient-option-card p-3 bg-white rounded-3 h-100 d-flex flex-column justify-content-between"
                          :class="{ 'gradient-card-selected': selectedBgGradient === gradient.id }"
                          role="button"
                          tabindex="0"
                          @click="setBgGradient(gradient.id)"
                          @keydown.enter="setBgGradient(gradient.id)"
                          @keydown.space.prevent="setBgGradient(gradient.id)"
                        >
                          <div>
                            <!-- Preview Box -->
                            <div class="gradient-preview-box rounded-3 mb-3 d-flex align-items-center justify-content-center position-relative overflow-hidden" :class="gradient.cssClass">
                              <div class="gradient-preview-overlay d-flex align-items-center justify-content-center">
                                <span v-if="selectedBgGradient === gradient.id" class="badge bg-white text-dark shadow-sm px-2.5 py-1.5 rounded-pill fw-bold d-flex align-items-center gap-1.5">
                                  <i class="bi bi-check-circle-fill text-primary"></i> Ativo
                                </span>
                                <span v-else class="badge bg-dark bg-opacity-75 text-light px-2.5 py-1 rounded-pill fw-medium preview-badge">
                                  Clique para aplicar
                                </span>
                              </div>
                            </div>

                            <!-- Card Header -->
                            <div class="d-flex align-items-center justify-content-between mb-1">
                              <h6 class="fw-bold mb-0 text-dark d-flex align-items-center gap-2">
                                <span>{{ gradient.name }}</span>
                                <span v-if="gradient.badge" class="badge bg-secondary bg-opacity-10 text-secondary fw-semibold font-monospace" style="font-size: 0.7rem;">
                                  {{ gradient.badge }}
                                </span>
                              </h6>
                              <div class="gradient-color-dots d-flex align-items-center gap-1">
                                <span 
                                  v-for="(color, idx) in gradient.colors" 
                                  :key="idx" 
                                  class="color-dot rounded-circle" 
                                  :style="{ backgroundColor: color }"
                                ></span>
                              </div>
                            </div>

                            <!-- Card Description -->
                            <p class="small text-muted mb-3">{{ gradient.description }}</p>
                          </div>

                          <!-- Card Footer Button / Indicator -->
                          <div class="d-flex justify-content-between align-items-center pt-2 border-top border-light">
                            <span class="small font-monospace" :class="selectedBgGradient === gradient.id ? 'text-primary fw-bold' : 'text-muted'">
                              {{ selectedBgGradient === gradient.id ? '✓ Selecionado' : 'Disponível' }}
                            </span>
                            <button 
                              type="button" 
                              class="btn btn-sm px-3 py-1 rounded-pill fw-semibold"
                              :class="selectedBgGradient === gradient.id ? 'btn-primary' : 'btn-outline-secondary'"
                              @click.stop="setBgGradient(gradient.id)"
                            >
                              {{ selectedBgGradient === gradient.id ? 'Ativo' : 'Aplicar' }}
                            </button>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Mock Data Tab Pane -->
              <div class="tab-pane fade" id="mock" role="tabpanel" aria-labelledby="mock-tab">
                
                <!-- Feedback Notification Alert -->
                <div v-if="mockNotification" class="alert settings-span d-flex align-items-center justify-content-between py-2 px-3 mb-3 rounded-3 shadow-sm border-0" :class="mockNotification.type === 'info' ? 'alert-info' : 'alert-success'">
                  <div class="d-flex align-items-center gap-2">
                    <i :class="mockNotification.type === 'info' ? 'bi-info-circle-fill' : 'bi-check-circle-fill'" class="bi fs-5"></i>
                    <span class="small fw-semibold">{{ mockNotification.message }}</span>
                  </div>
                  <button type="button" class="btn-close custom-btn-close btn-close-sm" @click="mockNotification = null"></button>
                </div>

                <!-- Simulation Active Indicator (if running) -->
                <div v-if="isMockSimulating" class="card settings-span border-0 bg-primary bg-opacity-10 rounded-3 p-3 mb-3 border-start border-4 border-primary">
                  <div class="d-flex align-items-center justify-content-between flex-wrap gap-2">
                    <div class="d-flex align-items-center gap-2">
                      <span class="spinner-grow spinner-grow-sm text-primary" role="status"></span>
                      <div>
                        <div class="fw-bold text-primary small">Simulação Contínua em Tempo Real Ativa</div>
                        <div class="text-muted small">Os valores de potência sofrem micro-oscilações a cada 2.5 segundos.</div>
                      </div>
                    </div>
                    <button class="btn btn-sm btn-outline-primary fw-semibold px-3 rounded-pill" type="button" @click="toggleMockSimulation()">
                      <i class="bi bi-pause-fill me-1"></i> Pausar
                    </button>
                  </div>
                </div>

                <!-- Primary Action Hub Card -->
                <div class="card border-0 bg-light rounded-3 p-3 mb-4 settings-span">
                  <div class="d-flex align-items-center justify-content-between mb-3">
                    <div>
                      <h6 class="mb-0 fw-bold text-muted text-uppercase small">Controlo de Dados Mock</h6>
                      <span class="text-muted small">Gere dados simulados para demonstração imediata ou teste de interface.</span>
                    </div>
                  </div>

                  <div class="d-flex flex-wrap gap-2.5">
                    <!-- Main Button to inject mock data -->
                    <button type="button" class="btn btn-mock-primary flex-fill d-flex align-items-center justify-content-center gap-2 py-2.5 px-3 fw-bold rounded-3" @click="loadMockData('default')">
                      <i class="bi bi-database-fill-up fs-5"></i>
                      <span>Carregar Dados Mock (Geral)</span>
                    </button>

                    <!-- Button to toggle live real-time simulation -->
                    <button type="button" class="btn flex-fill d-flex align-items-center justify-content-center gap-2 py-2.5 px-3 fw-bold rounded-3" :class="isMockSimulating ? 'btn-mock-pulse' : 'btn-mock-sim'" @click="toggleMockSimulation()">
                      <i :class="isMockSimulating ? 'bi-stop-circle-fill text-danger' : 'bi-play-circle-fill text-primary'" class="fs-5"></i>
                      <span>{{ isMockSimulating ? 'Parar Simulação' : 'Simulação Tempo Real' }}</span>
                    </button>

                    <!-- Button to reset mock data -->
                    <button type="button" class="btn btn-mock-reset d-flex align-items-center justify-content-center gap-2 py-2.5 px-3 fw-semibold rounded-3" @click="resetMockData()">
                      <i class="bi bi-arrow-counterclockwise"></i>
                      <span>Limpar / Repor</span>
                    </button>
                  </div>
                </div>

                <!-- Preset Scenarios Card -->
                <div class="card border-0 bg-light rounded-3 p-3 mb-4 settings-left">
                  <h6 class="mb-3 fw-bold text-muted text-uppercase small">Cenários Predefinidos</h6>
                  <div class="row g-3">
                    <!-- Scenario: Solar Self-Consumption -->
                    <div class="col-md-4">
                      <div class="p-3 bg-white rounded-3 shadow-sm h-100 d-flex flex-column justify-content-between mock-scenario-card" role="button" @click="loadMockData('solar')">
                        <div>
                          <div class="d-flex align-items-center justify-content-between mb-2">
                            <span class="badge bg-warning bg-opacity-25 text-warning fw-bold px-2 py-1 rounded-2">
                              <i class="bi bi-sun-fill me-1"></i> Solar
                            </span>
                            <i class="bi bi-arrow-right-short text-muted fs-5"></i>
                          </div>
                          <h6 class="fw-bold mb-1 text-dark">Autoconsumo Solar</h6>
                          <p class="small text-muted mb-3">Produção solar abundante (4.6 kW) com consumo equilibrado da casa e BEV.</p>
                        </div>
                        <div class="d-flex justify-content-between align-items-center pt-2 border-top border-light">
                          <span class="small font-monospace text-muted">☀️ 4600W / 🏠 1650W</span>
                          <span class="badge bg-primary bg-opacity-10 text-primary fw-semibold">Aplicar</span>
                        </div>
                      </div>
                    </div>

                    <!-- Scenario: Peak / Alert -->
                    <div class="col-md-4">
                      <div class="p-3 bg-white rounded-3 shadow-sm h-100 d-flex flex-column justify-content-between mock-scenario-card" role="button" @click="loadMockData('peak')">
                        <div>
                          <div class="d-flex align-items-center justify-content-between mb-2">
                            <span class="badge bg-danger bg-opacity-25 text-danger fw-bold px-2 py-1 rounded-2">
                              <i class="bi bi-lightning-charge-fill me-1"></i> Alerta
                            </span>
                            <i class="bi bi-arrow-right-short text-muted fs-5"></i>
                          </div>
                          <h6 class="fw-bold mb-1 text-dark">Pico / Sobrecarga</h6>
                          <p class="small text-muted mb-3">Consumo elevado perto do limite da potência contratada (ativa alerta visual).</p>
                        </div>
                        <div class="d-flex justify-content-between align-items-center pt-2 border-top border-light">
                          <span class="small font-monospace text-muted">⚠️ 6480W / 🌙 Noite</span>
                          <span class="badge bg-danger bg-opacity-10 text-danger fw-semibold">Aplicar</span>
                        </div>
                      </div>
                    </div>

                    <!-- Scenario: EV Maximum Charging -->
                    <div class="col-md-4">
                      <div class="p-3 bg-white rounded-3 shadow-sm h-100 d-flex flex-column justify-content-between mock-scenario-card" role="button" @click="loadMockData('ev')">
                        <div>
                          <div class="d-flex align-items-center justify-content-between mb-2">
                            <span class="badge bg-info bg-opacity-25 text-info fw-bold px-2 py-1 rounded-2">
                              <i class="bi bi-ev-front me-1"></i> 2x Veículos
                            </span>
                            <i class="bi bi-arrow-right-short text-muted fs-5"></i>
                          </div>
                          <h6 class="fw-bold mb-1 text-dark">Carga Dupla BEV</h6>
                          <p class="small text-muted mb-3">Carregamento simultâneo do BEV (7.4 kW) e BEV2 (3.7 kW) com histórico.</p>
                        </div>
                        <div class="d-flex justify-content-between align-items-center pt-2 border-top border-light">
                          <span class="small font-monospace text-muted">🚗 7.4 kW + 3.7 kW</span>
                          <span class="badge bg-info bg-opacity-10 text-info fw-semibold">Aplicar</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Detailed Mock (History & Sessions) -->
                <div class="card border-0 bg-light rounded-3 p-3 mb-4 settings-right">
                  <div class="d-flex align-items-center justify-content-between mb-2">
                    <div>
                      <h6 class="mb-0 fw-bold text-muted text-uppercase small">Histórico & Sessões (PowerDetail)</h6>
                      <span class="text-muted small">Geração de curvas de consumo diário e registos de carregamento BEV simulados.</span>
                    </div>
                    <span v-if="isMockActive" class="badge bg-warning bg-opacity-25 text-warning fw-bold px-2.5 py-1 rounded-2">
                      <i class="bi bi-stars me-1"></i> Ativo
                    </span>
                  </div>

                  <div class="p-3 bg-white rounded-3 shadow-sm mb-3">
                    <div class="d-flex align-items-center justify-content-between gap-2">
                      <div>
                        <div class="fw-semibold text-dark">Modo Mock nos Ecrãs de Detalhe</div>
                        <div class="small text-muted">Apresenta gráficos de consumo (Casa/Solar) e histórico de sessões (BEV) sem necessitar de servidor.</div>
                      </div>
                      <div class="form-check form-switch fs-5 mb-0">
                        <input class="form-check-input" type="checkbox" id="mockDetailSwitch" v-model="isMockActive">
                      </div>
                    </div>
                  </div>

                  <div class="d-flex flex-wrap gap-2">
                    <button type="button" class="btn btn-sm btn-outline-primary fw-semibold px-3 py-2 rounded-3 d-flex align-items-center gap-1.5" @click="loadMockDetails('graph')">
                      <i class="bi bi-bar-chart-line-fill"></i>
                      <span>Simular Gráficos de Consumo</span>
                    </button>
                    <button type="button" class="btn btn-sm btn-outline-success fw-semibold px-3 py-2 rounded-3 d-flex align-items-center gap-1.5" @click="loadMockDetails('sessions')">
                      <i class="bi bi-ev-station-fill"></i>
                      <span>Simular Sessões BEV</span>
                    </button>
                  </div>
                </div>

                <!-- Custom Parameters Injector -->
                <div class="card border-0 bg-light rounded-3 p-3 settings-span">
                  <div class="d-flex align-items-center justify-content-between mb-3">
                    <h6 class="mb-0 fw-bold text-muted text-uppercase small">Ajuste Manual dos Sensores</h6>
                    <button class="btn btn-sm btn-outline-secondary fw-semibold" type="button" @click="applyCustomMock()">
                      <i class="bi bi-check2-circle me-1"></i> Aplicar Valores
                    </button>
                  </div>
                  <div class="row g-3">
                    <div class="col-lg col-md-3 col-6">
                      <label class="form-label small fw-medium">Rede / Casa (W)</label>
                      <input type="number" class="form-control" v-model.number="mockCustom.housePower">
                    </div>
                    <div class="col-lg col-md-3 col-6">
                      <label class="form-label small fw-medium">Solar (W)</label>
                      <input type="number" class="form-control" v-model.number="mockCustom.solarPower">
                    </div>
                    <div class="col-lg col-md-3 col-6">
                      <label class="form-label small fw-medium">BEV 1 (W)</label>
                      <input type="number" class="form-control" v-model.number="mockCustom.car1Power">
                    </div>
                    <div class="col-lg col-md-3 col-6">
                      <label class="form-label small fw-medium">BEV 2 (W)</label>
                      <input type="number" class="form-control" v-model.number="mockCustom.car2Power">
                    </div>
                    <div class="col-lg col-md-4 col-6">
                      <label class="form-label small fw-medium">Temperatura (°C)</label>
                      <input type="number" class="form-control" v-model.number="mockCustom.temp">
                    </div>
                    <div class="col-lg col-md-4 col-6">
                      <label class="form-label small fw-medium">Humidade (%)</label>
                      <input type="number" class="form-control" v-model.number="mockCustom.humidity">
                    </div>
                    <div class="col-lg col-md-4 col-12">
                      <label class="form-label small fw-medium">Condição Clima</label>
                      <input type="text" class="form-control" v-model="mockCustom.weatherDesc" placeholder="ex: Sol e Nuvens">
                    </div>
                  </div>
                </div>

              </div>

              <div class="tab-pane fade" id="integrations" role="tabpanel" aria-labelledby="integrations-tab">
                <div class="card border-0 bg-light rounded-3 p-3 mb-4">
                  <div class="d-flex align-items-center justify-content-between mb-3">
                    <h6 class="mb-0 fw-bold text-muted text-uppercase small">EVFlow</h6>
                  </div>
                  <label for="evflowApiKey" class="form-label fw-semibold">API Key</label>
                  <div class="input-group">
                    <input :type="showEvflowKey ? 'text' : 'password'" class="form-control form-control-lg" id="evflowApiKey"
                           placeholder="Paste your EVFlow API key" autocomplete="off" v-model.trim="evflowConfig.apiKey">
                    <button class="btn btn-outline-secondary" type="button" @click="showEvflowKey = !showEvflowKey"
                            :title="showEvflowKey ? 'Hide key' : 'Show key'">
                      <i class="bi" :class="showEvflowKey ? 'bi-eye-slash-fill' : 'bi-eye-fill'"></i>
                    </button>
                    <button class="btn btn-apply px-4 fw-semibold" type="button" :disabled="evflowTesting || !evflowConfig.apiKey" @click="testEvflow()">
                      <span v-if="evflowTesting" class="spinner-border spinner-border-sm me-1"></span>
                      Test
                    </button>
                  </div>
                  <div class="mt-2 small" v-if="evflowStatus">
                    <span :class="evflowStatus.ok ? 'text-success' : 'text-danger'" class="fw-bold">
                      <i class="bi me-1" :class="evflowStatus.ok ? 'bi-check-circle-fill' : 'bi-exclamation-circle-fill'"></i>{{ evflowStatus.message }}
                    </span>
                  </div>
                  <div class="mt-2 small text-muted">
                    The key is saved to the server (PUT /integrations) and locally when you press Save Configuration. The connection test is currently mocked.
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

body {
    font-family: 'Plus Jakarta Sans Variable', sans-serif !important;
    background: #000000 !important;
    color: #ffffff !important;
}

/* BURN-IN PROTECTION */
.pixel-shift {
    transform: var(--pixel-shift, none);
    transition: transform 1s ease;
}

.night-blackout {
    position: fixed;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    z-index: 2000; /* above the Bootstrap modal and its backdrop */
    background: #000000;
    color: #64748b;
    font-size: 0.9rem;
    text-align: center;
    padding: 1rem;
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

/* BACKGROUND GRADIENT PRESETS */
.bg-gradient-default,
.bg-main-glow {
    background: radial-gradient(ellipse at top, rgba(92, 156, 255, 0.2) 0%, rgba(5, 8, 28, 0) 100%),
                linear-gradient(180deg, #080d2c 0%, #05081c 100%);
}

.bg-gradient-cyber-violet {
    background: radial-gradient(ellipse at top, rgba(168, 85, 247, 0.25) 0%, rgba(15, 7, 34, 0) 100%),
                linear-gradient(180deg, #130a2a 0%, #080414 100%);
}

.bg-gradient-christmas {
    background: radial-gradient(circle at 20% 0%, rgba(239, 68, 68, 0.28) 0%, transparent 60%),
                radial-gradient(circle at 80% 0%, rgba(16, 185, 129, 0.25) 0%, transparent 60%),
                radial-gradient(circle at 50% 25%, rgba(245, 158, 11, 0.15) 0%, transparent 50%),
                linear-gradient(180deg, #18090d 0%, #08140c 50%, #030a06 100%);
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
  background: linear-gradient(180deg, #151e41 0%, #080d2c 100%);
  border: 1px solid rgba(92, 156, 255, 0.3);
  border-radius: 1.5rem; /* Matches rounded-4 */
  overflow: hidden;
}

.btn {
  border-radius: 0.75rem;
  font-weight: 600;
  user-select: none;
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
  text-decoration: none;
}

.config-btn-icon {
  color: #38bdf8;
  font-size: 1.15rem;
}

.config-btn-text {
  color: inherit;
  font-size: 0.95rem;
  font-weight: 600;
  line-height: 1;
}

/* Modal Buttons Styling */
.custom-btn-close {
  border-radius: 0.5rem;
  padding: 0.5rem;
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

.custom-tab-btn.active {
  background: #ffffff !important;
  color: #0284c7 !important;
}

/* Server Configuration Apply Button */
.btn-apply {
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
  color: #ffffff !important;
  border: none;
  border-radius: 0 0.5rem 0.5rem 0;
  padding: 0.6rem 1.25rem;
  font-size: 0.95rem;
}

/* Billing Cycle Segmented Control Buttons */
.btn-cycle-option {
  color: #64748b;
  font-weight: 600;
  font-size: 0.9rem;
  padding: 0.5rem 0.75rem;
  background: transparent;
}

.btn-check:checked + .btn-cycle-option {
  background: #e0f2fe !important;
  color: #0369a1 !important;
  font-weight: 700;
}

/* Settings Modal Width */
.modal-dialog.settings-modal {
  --bs-modal-width: min(1140px, 95vw);
  --bs-modal-margin: 0.75rem;
}

/* Compact Settings Layout */
.settings-modal .modal-header {
  padding-top: 0.75rem !important;
  padding-bottom: 0.5rem;
}

.settings-modal .modal-body {
  padding-top: 0.5rem;
  padding-bottom: 0.75rem !important;
}

.settings-modal .modal-footer {
  padding-top: 0;
  padding-bottom: 0.5rem !important;
}

.settings-modal .card.p-3 {
  padding: 0.75rem !important;
}

.settings-modal .card h6.mb-3 {
  margin-bottom: 0.5rem !important;
}

.settings-modal .form-label {
  margin-bottom: 0.15rem;
}

.settings-modal .form-control-lg {
  min-height: 0;
  padding: 0.375rem 0.75rem;
  font-size: 1rem;
}

.settings-modal #mock .btn-sm {
  padding: 0.375rem 0.5rem !important;
  font-size: 0.8rem;
}

.settings-modal .mock-scenario-card {
  padding: 0.6rem !important;
}

.settings-modal .mock-scenario-card p {
  margin-bottom: 0.5rem !important;
}

@media (min-width: 992px) {
  .settings-modal #general.active,
  .settings-modal #energy.active,
  .settings-modal #mock.active {
    display: grid;
    grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
    grid-auto-flow: row dense;
    align-content: start;
    gap: 0.75rem;
  }

  .settings-modal #general > *,
  .settings-modal #energy > *,
  .settings-modal #mock > * {
    margin-bottom: 0 !important;
  }

  .settings-modal .settings-span {
    grid-column: 1 / -1;
  }

  .settings-modal .settings-left,
  .settings-modal #energy > :nth-child(-n + 2) {
    grid-column: 1;
  }

  .settings-modal .settings-right,
  .settings-modal #energy > :nth-child(n + 3) {
    grid-column: 2;
  }
}

/* Modal Footer Action Buttons */
.btn-modal-cancel {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #475569;
  border-radius: 0.65rem;
  font-size: 0.95rem;
}

.btn-modal-save {
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
  border: none;
  color: #ffffff;
  border-radius: 0.65rem;
  font-size: 0.95rem;
}

.text-info {
  color: #5c9cff !important;
}

.text-monospace {
  font-family: "Chivo Mono Variable", monospace;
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

/* Mock Data Tab Controls */
.btn-mock-primary {
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
  color: #ffffff !important;
  border: none;
  font-size: 0.95rem;
}

.btn-mock-sim {
  background: #ffffff;
  border: 1px solid #cbd5e1;
  color: #0f172a;
  font-size: 0.95rem;
}

.btn-mock-pulse {
  background: #fef2f2;
  border: 1px solid #fca5a5;
  color: #991b1b;
  font-size: 0.95rem;
}

.btn-mock-reset {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #64748b;
  font-size: 0.95rem;
}

.mock-scenario-card {
  cursor: pointer;
  border: 1px solid rgba(0, 0, 0, 0.06);
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.mock-scenario-card:active {
  transform: translateY(0) scale(0.98);
}

/* Theme Sub-Tabs */
.theme-subtab-btn {
  color: #64748b;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
  font-size: 0.85rem;
}

.theme-subtab-btn.active {
  background: #0284c7 !important;
  color: #ffffff !important;
  border-color: #0284c7 !important;
}

/* Gradient Selector Cards */
.gradient-option-card {
  border: 2px solid #e2e8f0;
  cursor: pointer;
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  user-select: none;
}

.gradient-option-card.gradient-card-selected {
  border-color: #0284c7;
  background-color: #f0f9ff !important;
}

.gradient-preview-box {
  height: 64px;
  width: 100%;
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.gradient-preview-overlay {
  width: 100%;
  height: 100%;
}

.preview-badge {
  opacity: 0.85;
  font-size: 0.75rem;
}

.color-dot {
  width: 12px;
  height: 12px;
  border: 1px solid rgba(0, 0, 0, 0.15);
  display: inline-block;
}
</style>
