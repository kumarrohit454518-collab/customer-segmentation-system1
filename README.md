# customer-segmentation-system1
customer segmentation project using python , panda, matplotlib, and k-means clustering  
/**
 * Core Application Orchestrator & UI Controller
 */

class AppController {
  constructor() {
    this.currentK = 5;
    this.activeTab = 'segmentation';
    this.filters = {
      gender: 'All',
      search: '',
      minAge: 18,
      maxAge: 70,
      minIncome: 10,
      maxIncome: 140,
      minScore: 1,
      maxScore: 100
    };
    this.kmeansResult = null;
    this.simulatedCustomer = null;
  }

  init() {
    this.bindEvents();
    this.recalculateAndRender();
  }

  bindEvents() {
    // Tab switching
    document.querySelectorAll('.nav-tab').forEach(tab => {
      tab.addEventListener('click', (e) => {
        const targetTab = e.currentTarget.dataset.tab;
        this.switchTab(targetTab);
      });
    });

    // K Slider Control
    const kSlider = document.getElementById('kSlider');
    const kValueDisplay = document.getElementById('kValueDisplay');
    if (kSlider) {
      kSlider.addEventListener('input', (e) => {
        this.currentK = parseInt(e.target.value);
        if (kValueDisplay) kValueDisplay.textContent = this.currentK;
        this.recalculateAndRender();
      });
    }

    // Dataset Search & Filters
    const searchInput = document.getElementById('tableSearchInput');
    if (searchInput) {
      searchInput.addEventListener('input', (e) => {
        this.filters.search = e.target.value;
        this.renderDatasetTable();
      });
    }

    const genderFilter = document.getElementById('genderFilterSelect');
    if (genderFilter) {
      genderFilter.addEventListener('change', (e) => {
        this.filters.gender = e.target.value;
        this.renderDatasetTable();
      });
    }

    // Modal Add Customer Controls
    const openAddBtn = document.getElementById('openAddCustomerModalBtn');
    const modalBackdrop = document.getElementById('addCustomerModal');
    const closeAddBtn = document.getElementById('closeModalBtn');
    const addForm = document.getElementById('addCustomerForm');

    if (openAddBtn && modalBackdrop) {
      openAddBtn.addEventListener('click', () => modalBackdrop.classList.add('open'));
    }
    if (closeAddBtn && modalBackdrop) {
      closeAddBtn.addEventListener('click', () => modalBackdrop.classList.remove('open'));
    }
    if (modalBackdrop) {
      modalBackdrop.addEventListener('click', (e) => {
        if (e.target === modalBackdrop) modalBackdrop.classList.remove('open');
      });
    }

    if (addForm) {
      addForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const gender = document.getElementById('newGender').value;
        const age = document.getElementById('newAge').value;
        const annualIncome = document.getElementById('newIncome').value;
        const spendingScore = document.getElementById('newScore').value;

        window.datasetManager.addCustomer({ gender, age, annualIncome, spendingScore });
        modalBackdrop.classList.remove('open');
        addForm.reset();
        this.showToast('✅ New Mall Customer Record Added Successfully!');
        this.recalculateAndRender();
      });
    }

    // Reset Data Button
    const resetBtn = document.getElementById('resetDatasetBtn');
    if (resetBtn) {
      resetBtn.addEventListener('click', () => {
        if (confirm('Are you sure you want to reset the dataset to default 200 records?')) {
          window.datasetManager.resetToDefault();
          this.simulatedCustomer = null;
          this.showToast('🔄 Dataset Reset to 200 Standard Records!');
          this.recalculateAndRender();
        }
      });
    }

    // Export CSV Button
    const exportBtn = document.getElementById('exportCsvBtn');
    if (exportBtn) {
      exportBtn.addEventListener('click', () => this.exportDatasetCSV());
    }

    // Live Simulator Form
    const simForm = document.getElementById('simulatorForm');
    if (simForm) {
      simForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const age = parseInt(document.getElementById('simAge').value);
        const gender = document.getElementById('simGender').value;
        const annualIncome = parseFloat(document.getElementById('simIncome').value);
        const spendingScore = parseInt(document.getElementById('simScore').value);

        const custObj = { age, gender, annualIncome, spendingScore };
        const pred = window.kmeansEngine.predictCustomerCluster(custObj, this.kmeansResult);
        
        this.simulatedCustomer = { ...custObj, ...pred };
        this.renderSimulationResult(this.simulatedCustomer);
        this.showToast(`🎯 Customer classified into Cluster ${pred.clusterId + 1}!`);

        // Update charts with highlight
        window.chartManager.renderMainScatter('mainScatterChart', this.kmeansResult, this.simulatedCustomer);
      });
    }
  }

  switchTab(tabName) {
    this.activeTab = tabName;
    document.querySelectorAll('.nav-tab').forEach(t => {
      t.classList.toggle('active', t.dataset.tab === tabName);
    });

    document.querySelectorAll('.tab-content').forEach(c => {
      c.style.display = c.id === `${tabName}TabContent` ? 'block' : 'none';
    });

    // Refresh charts if entering tab
    if (tabName === 'segmentation' && this.kmeansResult) {
      window.chartManager.renderMainScatter('mainScatterChart', this.kmeansResult, this.simulatedCustomer);
      window.chartManager.renderAgeScatter('ageScatterChart', this.kmeansResult);
    } else if (tabName === 'elbow') {
      const elbowData = window.kmeansEngine.computeElbowCurve(window.datasetManager.getAll());
      window.chartManager.renderElbowChart('elbowChart', elbowData, this.currentK);
    } else if (tabName === 'analytics') {
      window.chartManager.renderGenderChart('genderDonutChart', window.datasetManager.getAll());
    }
  }

  recalculateAndRender() {
    const rawData = window.datasetManager.getAll();

    // 1. Run K-Means
    this.kmeansResult = window.kmeansEngine.runKMeans(rawData, this.currentK, ['annualIncome', 'spendingScore']);

    // 2. Render Header Stats
    this.renderHeaderStats(rawData);

    // 3. Render Visual Charts
    if (this.activeTab === 'segmentation') {
      window.chartManager.renderMainScatter('mainScatterChart', this.kmeansResult, this.simulatedCustomer);
      window.chartManager.renderAgeScatter('ageScatterChart', this.kmeansResult);
    }

    // 4. Render Persona Strategy Cards
    this.renderPersonaCards();

    // 5. Render Data Table
    this.renderDatasetTable();
  }

  renderHeaderStats(rawData) {
    const totalCountEl = document.getElementById('statTotalCustomers');
    const avgIncEl = document.getElementById('statAvgIncome');
    const avgScoreEl = document.getElementById('statAvgScore');
    const wcssEl = document.getElementById('statInertiaWCSS');

    if (totalCountEl) totalCountEl.textContent = rawData.length;
    
    if (rawData.length > 0) {
      const avgInc = Math.round(rawData.reduce((s, d) => s + d.annualIncome, 0) / rawData.length);
      const avgScore = Math.round(rawData.reduce((s, d) => s + d.spendingScore, 0) / rawData.length);
      if (avgIncEl) avgIncEl.textContent = `$${avgInc}k`;
      if (avgScoreEl) avgScoreEl.textContent = `${avgScore} / 100`;
    }

    if (wcssEl && this.kmeansResult) {
      wcssEl.textContent = this.kmeansResult.inertia.toLocaleString();
    }
  }

  renderPersonaCards() {
    const container = document.getElementById('personaCardsContainer');
    if (!container || !this.kmeansResult) return;

    const totalCount = window.datasetManager.getAll().length;
    let html = '';

    this.kmeansResult.clusters.forEach(cluster => {
      const profile = window.personaEngine.profileCluster(cluster, totalCount);

      html += `
        <div class="glass-panel p-6 relative overflow-hidden transition-transform duration-300 hover:-translate-y-1">
          <!-- Cluster Color Ribbon -->
          <div class="absolute top-0 left-0 right-0 h-1.5" style="background-color: ${cluster.color.stroke}"></div>
          
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2">
              <span class="w-3.5 h-3.5 rounded-full" style="background-color: ${cluster.color.stroke}"></span>
              <h3 class="text-lg font-bold text-white">Cluster ${cluster.id + 1}</h3>
            </div>
            <span class="badge ${profile.badgeColor}">${profile.pctOfTotal}% of Shoppers</span>
          </div>

          <h4 class="text-md font-semibold text-indigo-300 mb-1">${profile.personaName}</h4>
          <p class="text-xs text-slate-400 italic mb-4">"${profile.tagline}"</p>

          <!-- Key Metrics Pills -->
          <div class="grid grid-cols-3 gap-2 mb-4">
            <div class="bg-slate-900/60 p-2.5 rounded-lg border border-slate-800 text-center">
              <div class="text-xs text-slate-400">Avg Income</div>
              <div class="text-sm font-bold text-white">$${profile.avgIncome}k</div>
            </div>
            <div class="bg-slate-900/60 p-2.5 rounded-lg border border-slate-800 text-center">
              <div class="text-xs text-slate-400">Avg Score</div>
              <div class="text-sm font-bold text-pink-400">${profile.avgSpendingScore}</div>
            </div>
            <div class="bg-slate-900/60 p-2.5 rounded-lg border border-slate-800 text-center">
              <div class="text-xs text-slate-400">Avg Age</div>
              <div class="text-sm font-bold text-cyan-400">${profile.avgAge} yrs</div>
            </div>
          </div>

          <p class="text-xs text-slate-300 mb-4 leading-relaxed">${profile.description}</p>

          <!-- Strategy List -->
          <div class="border-t border-slate-800/80 pt-3">
            <div class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Targeted Action Matrix</div>
            <ul class="space-y-1.5 mb-4">
              ${profile.marketingStrategies.map(s => `<li class="text-xs text-slate-300 flex items-start gap-1.5"><span class="text-indigo-400 mt-0.5">•</span><span>${s}</span></li>`).join('')}
            </ul>

            <!-- Push Campaign Box -->
            <div class="bg-indigo-950/40 border border-indigo-500/20 p-3 rounded-lg">
              <div class="text-[10px] font-bold text-indigo-400 uppercase tracking-wider mb-1">Recommended Campaign Copy</div>
              <p class="text-xs text-slate-300 italic">"${profile.campaignTemplate}"</p>
            </div>
          </div>
        </div>
      `;
    });

    container.innerHTML = html;
  }

  renderDatasetTable() {
    const tbody = document.getElementById('datasetTableBody');
    if (!tbody) return;

    const filtered = window.datasetManager.filterData(this.filters);
    const countDisplay = document.getElementById('tableRecordCount');
    if (countDisplay) countDisplay.textContent = `Showing ${filtered.length} Records`;

    // Map cluster assignments from latest kmeans
    const assignmentMap = {};
    if (this.kmeansResult) {
      this.kmeansResult.clusters.forEach(c => {
        c.members.forEach(m => {
          assignmentMap[m.customerId] = { id: c.id, color: c.color };
        });
      });
    }

    if (filtered.length === 0) {
      tbody.innerHTML = `<tr><td colspan="7" class="text-center py-8 text-slate-500">No matching customer records found</td></tr>`;
      return;
    }

    let html = '';
    filtered.forEach(item => {
      const clusterInfo = assignmentMap[item.customerId] || { id: 0, color: { stroke: '#94a3b8' } };
      html += `
        <tr>
          <td class="font-semibold text-slate-300">#${item.customerId}</td>
          <td>
            <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium ${item.gender === 'Female' ? 'bg-pink-500/10 text-pink-400 border border-pink-500/20' : 'bg-blue-500/10 text-blue-400 border border-blue-500/20'}">
              ${item.gender}
            </span>
          </td>
          <td>${item.age}</td>
          <td class="font-semibold text-white">$${item.annualIncome}k</td>
          <td>
            <div class="flex items-center gap-2">
              <span class="font-medium ${item.spendingScore > 60 ? 'text-emerald-400' : item.spendingScore < 40 ? 'text-amber-400' : 'text-slate-300'}">${item.spendingScore}</span>
              <div class="w-16 h-1.5 bg-slate-800 rounded-full overflow-hidden">
                <div class="h-full bg-indigo-500" style="width: ${item.spendingScore}%"></div>
              </div>
            </div>
          </td>
          <td>
            <span class="badge text-xs" style="background-color: ${clusterInfo.color.stroke}22; color: ${clusterInfo.color.stroke}; border-color: ${clusterInfo.color.stroke}44">
              Cluster ${clusterInfo.id + 1}
            </span>
          </td>
          <td>
            <span class="text-xs text-slate-400">${item.recency}d ago (${item.visitFrequency}x/mo)</span>
          </td>
        </tr>
      `;
    });

    tbody.innerHTML = html;
  }

  renderSimulationResult(sim) {
    const box = document.getElementById('simulationResultBox');
    if (!box) return;

    const profile = window.personaEngine.profileCluster({
      id: sim.clusterId,
      color: sim.color,
      centroid: sim.centroid,
      members: []
    }, 200);

    box.innerHTML = `
      <div class="p-5 rounded-xl border border-indigo-500/30 bg-gradient-to-r from-indigo-950/60 to-purple-950/40">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs uppercase font-bold text-amber-400 tracking-wider">Classification Result</span>
          <span class="badge" style="background-color: ${sim.color.stroke}33; color: ${sim.color.stroke}; border-color: ${sim.color.stroke}">
            Assigned to Cluster ${sim.clusterId + 1}
          </span>
        </div>
        <h3 class="text-xl font-bold text-white mb-1">${profile.personaName}</h3>
        <p class="text-xs text-slate-300 mb-3">${profile.description}</p>
        
        <div class="bg-slate-900/80 p-3 rounded-lg border border-slate-800 mb-3">
          <div class="text-xs font-bold text-slate-400 mb-1">Recommended Direct Marketing Campaign:</div>
          <p class="text-xs text-indigo-300 italic">"${profile.campaignTemplate}"</p>
        </div>

        <div class="text-xs text-slate-400">
          <span class="font-semibold text-slate-200">Optimal Delivery Channels:</span> ${profile.bestChannels}
        </div>
      </div>
    `;
    box.style.display = 'block';
  }

  exportDatasetCSV() {
    const rawData = window.datasetManager.getAll();
    const assignmentMap = {};
    if (this.kmeansResult) {
      this.kmeansResult.clusters.forEach(c => {
        c.members.forEach(m => {
          assignmentMap[m.customerId] = c.id + 1;
        });
      });
    }

    let csvContent = 'data:text/csv;charset=utf-8,CustomerID,Gender,Age,AnnualIncome_k,SpendingScore_1to100,AssignedCluster\n';
    rawData.forEach(d => {
      const clusterId = assignmentMap[d.customerId] || 1;
      csvContent += `${d.customerId},${d.gender},${d.age},${d.annualIncome},${d.spendingScore},Cluster ${clusterId}\n`;
    });

    const encodedUri = encodeURI(csvContent);
    const link = document.createElement('a');
    link.setAttribute('href', encodedUri);
    link.setAttribute('download', `mall_customer_segmentation_k${this.currentK}.csv`);
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    this.showToast('📥 Segmented CSV Dataset Downloaded Successfully!');
  }

  showToast(message) {
    let toast = document.getElementById('appToast');
    if (!toast) {
      toast = document.createElement('div');
      toast.id = 'appToast';
      toast.className = 'fixed bottom-6 right-6 z-50 bg-slate-900 border border-indigo-500/40 text-slate-100 px-5 py-3 rounded-xl shadow-2xl text-sm font-medium transition-all duration-300 opacity-0 pointer-events-none transform translate-y-2';
      document.body.appendChild(toast);
    }
    toast.textContent = message;
    toast.classList.remove('opacity-0', 'pointer-events-none', 'translate-y-2');
    setTimeout(() => {
      toast.classList.add('opacity-0', 'pointer-events-none', 'translate-y-2');
    }, 3200);
  }
}

// Initialize on DOM load
document.addEventListener('DOMContentLoaded', () => {
  window.appController = new AppController();
  window.appController.init();
});
