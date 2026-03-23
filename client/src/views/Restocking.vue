<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Recommendations</h2>
      <p>Set a budget to see optimized restocking recommendations within your spending limit.</p>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Budget Configuration</h3>
        <span class="budget-display">{{ formatCurrency(budget) }}</span>
      </div>
      <div class="slider-section">
        <div class="slider-labels">
          <span>$50,000</span>
          <span>$1,000,000</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          :min="50000"
          :max="1000000"
          :step="10000"
          v-model.number="budget"
          @change="onSliderRelease"
        />
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">
          Recommended Items
          <span v-if="!loadingRecommendations && recommendations.length > 0" class="summary-inline">
            &mdash; {{ recommendations.length }} items &middot; Total: {{ formatCurrency(totalCost) }}
          </span>
        </h3>
        <button
          class="btn-primary"
          :disabled="orderSubmitted || loadingRecommendations || recommendations.length === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Submitting...' : 'Place Order' }}
        </button>
      </div>

      <div v-if="successMessage" class="banner-success">
        {{ successMessage }}
      </div>
      <div v-if="orderError" class="banner-error">
        {{ orderError }}
      </div>

      <div v-if="loadingRecommendations" class="loading">Loading recommendations...</div>
      <div v-else-if="recommendations.length === 0" class="empty-state">
        No items fit within the selected budget. Try increasing your budget.
      </div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>SKU</th>
              <th>Item Name</th>
              <th>Shortage Gap (units)</th>
              <th>Unit Cost</th>
              <th>Total Cost</th>
              <th>Trend</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in recommendations" :key="item.sku">
              <td><strong>{{ item.sku }}</strong></td>
              <td>{{ item.name }}</td>
              <td>{{ item.gap.toLocaleString() }}</td>
              <td>{{ formatCurrency(item.unit_cost) }}</td>
              <td><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
              <td>
                <span :class="['badge', item.trend]">{{ item.trend }}</span>
              </td>
            </tr>
          </tbody>
          <tfoot>
            <tr class="summary-row">
              <td colspan="6" class="summary-cell">
                {{ recommendations.length }} items &middot; Total: {{ formatCurrency(totalCost) }}
              </td>
            </tr>
          </tfoot>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { api } from '../api'

export default {
  name: 'Restocking',
  data() {
    return {
      budget: 100000,
      recommendations: [],
      loadingRecommendations: false,
      submitting: false,
      orderSubmitted: false,
      successMessage: '',
      orderError: '',
      debounceTimer: null
    }
  },
  computed: {
    totalCost() {
      return this.recommendations.reduce((sum, item) => sum + item.total_cost, 0)
    }
  },
  watch: {
    budget(newVal) {
      this.orderSubmitted = false
      this.successMessage = ''
      this.orderError = ''
      clearTimeout(this.debounceTimer)
      this.debounceTimer = setTimeout(() => {
        this.loadRecommendations(newVal)
      }, 400)
    }
  },
  methods: {
    formatCurrency(value) {
      return '$' + value.toLocaleString('en-US', { minimumFractionDigits: 0, maximumFractionDigits: 0 })
    },
    onSliderRelease() {
      clearTimeout(this.debounceTimer)
      this.loadRecommendations(this.budget)
    },
    async loadRecommendations(budget) {
      this.loadingRecommendations = true
      try {
        this.recommendations = await api.getRestockingRecommendations(budget)
      } catch (err) {
        this.recommendations = []
        this.orderError = 'Failed to load recommendations: ' + err.message
      } finally {
        this.loadingRecommendations = false
      }
    },
    async placeOrder() {
      if (this.recommendations.length === 0 || this.submitting) return
      this.submitting = true
      this.successMessage = ''
      this.orderError = ''
      try {
        const items = this.recommendations.map(item => ({
          sku: item.sku,
          name: item.name,
          quantity: item.gap,
          unit_price: item.unit_cost
        }))
        const result = await api.submitRestockingOrder({
          items,
          total_value: this.totalCost
        })
        this.successMessage = `Order submitted successfully! Order #${result.order_number} placed. Expected delivery in 14 days.`
        this.orderSubmitted = true
      } catch (err) {
        this.orderError = 'Failed to submit order: ' + (err.response?.data?.message || err.message)
      } finally {
        this.submitting = false
      }
    }
  },
  mounted() {
    this.loadRecommendations(this.budget)
  }
}
</script>

<style scoped>
.slider-section {
  padding: 0.5rem 0 0.25rem;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.summary-inline {
  font-size: 0.938rem;
  font-weight: 500;
  color: #64748b;
  letter-spacing: 0;
}

.btn-primary {
  padding: 0.5rem 1.25rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.banner-success {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  font-weight: 500;
}

.banner-error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 0.875rem 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.summary-row {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
}

.summary-cell {
  padding: 0.625rem 0.75rem;
  font-size: 0.875rem;
  font-weight: 600;
  color: #334155;
  text-align: right;
}
</style>
