<script setup>
/**
 * @file CreateWorkOrderPage.vue
 * @description Work order creation page.
 */

import { computed, onMounted, ref } from 'vue';
import { useRouter } from 'vue-router';
import { useI18n } from 'vue-i18n';

import Button from 'primevue/button';
import Card from 'primevue/card';
import DatePicker from 'primevue/datepicker';
import InputText from 'primevue/inputtext';
import Select from 'primevue/select';
import Textarea from 'primevue/textarea';
import Message from 'primevue/message';

import { useCustomerStore } from '../../customer-management/application/customer.store';
import { useVehicleStore } from '../../fleet-management/application/vehicle.store';
import { useMechanicStore } from '../../staff-coordination/application/mechanic.store';
import { useWorkOrderStore } from '../application/work-order.store';

const { t } = useI18n();

const router = useRouter();

const vehicleStore = useVehicleStore();
const customerStore = useCustomerStore();
const mechanicStore = useMechanicStore();
const workOrderStore = useWorkOrderStore();

const form = ref({
  customerId: null,
  vehicleId: null,
  mechanicId: null,
  estimatedDate: null,
  description: ''
});

const autoCustomerName = ref('');
const saveError = ref('');
const submitted = ref(false);
const fieldErrors = computed(() => ({
  vehicle: !form.value.vehicleId,
  customer: Boolean(form.value.vehicleId) && !form.value.customerId,
  mechanic: !form.value.mechanicId,
  estimatedDate: !(form.value.estimatedDate instanceof Date) || Number.isNaN(form.value.estimatedDate.getTime()),
  description: !form.value.description.trim()
}));

/**
 * Loads initial data.
 */
onMounted(async () => {
  await customerStore.fetchCustomers();
  await vehicleStore.fetchVehicles();
  await mechanicStore.fetchMechanics();
});

/**
 * Updates customer automatically
 * when vehicle changes.
 */
const handleVehicleChange = () => {
  const selectedVehicle =
      vehicleStore.vehicles.find(
          (vehicle) =>
              vehicle.id === form.value.vehicleId
      );

  if (!selectedVehicle) {
    form.value.customerId = null;
    autoCustomerName.value = '';

    return;
  }

  form.value.customerId =
      selectedVehicle.customerId;

  const customer =
      customerStore.customers.find(
          (item) =>
              String(item.id) ===
              String(selectedVehicle.customerId)
      );

  autoCustomerName.value = customer
      ? customer.fullName
      : t('workOrders.create.customerNotFound');
};

/**
 * Saves work order.
 */
const saveOrder = async () => {
  saveError.value = '';
  submitted.value = true;
  if (Object.values(fieldErrors.value).some(Boolean)) {
    return;
  }

  try {
    await workOrderStore.addWorkOrder(
        form.value
    );

    router.push('/work-orders');
  } catch (error) {
    saveError.value = error.response?.data?.message || 'No se pudo crear la orden. Revisa los datos e inténtalo nuevamente.';
    console.error(error);
  }
};

/**
 * Cancels creation process.
 */
const cancel = () => {
  router.push('/work-orders');
};
</script>

<template>
  <div class="create-wo-container">
    <Message v-if="saveError" severity="error" :closable="false">{{ saveError }}</Message>
    <div class="header-section">
      <h1>
        {{ t('workOrders.create.title') }}
      </h1>

      <p>{{ t('workOrders.create.requiredHint') }}</p>
    </div>

    <Card class="form-card">
      <template #content>
        <div class="form-grid">
          <div class="field">
            <label for="order-vehicle">
              {{
                t(
                    'workOrders.create.vehicle'
                )
              }}
              <span aria-hidden="true"> *</span>
            </label>

            <Select
                inputId="order-vehicle"
                :invalid="submitted && (fieldErrors.vehicle || fieldErrors.customer)"
                :aria-describedby="submitted && (fieldErrors.vehicle || fieldErrors.customer) ? 'order-vehicle-error' : undefined"
                aria-required="true"
                v-model="form.vehicleId"
                :options="vehicleStore.vehicles"
                optionLabel="plate"
                optionValue="id"
                filter
                :placeholder="
                t(
                  'workOrders.create.vehiclePlaceholder'
                )
              "
                class="w-full"
                @change="handleVehicleChange"
            />
            <small v-if="submitted && (fieldErrors.vehicle || fieldErrors.customer)" id="order-vehicle-error" class="field-error" role="alert">{{ t(fieldErrors.vehicle ? 'workOrders.create.validation.vehicle' : 'workOrders.create.validation.customer') }}</small>
          </div>

          <div class="field">
            <label for="order-customer">
              {{
                t(
                    'workOrders.create.customer'
                )
              }}
            </label>

            <InputText
                id="order-customer"
                v-model="autoCustomerName"
                disabled
                class="w-full locked-input"
                :placeholder="
                t(
                  'workOrders.create.customerPlaceholder'
                )
              "
            />
          </div>

          <div class="field">
            <label for="order-mechanic">
              {{
                t(
                    'workOrders.create.mechanic'
                )
              }}
              <span aria-hidden="true"> *</span>
            </label>

            <Select
                inputId="order-mechanic"
                :invalid="submitted && fieldErrors.mechanic"
                :aria-describedby="submitted && fieldErrors.mechanic ? 'order-mechanic-error' : undefined"
                aria-required="true"
                v-model="form.mechanicId"
                :options="mechanicStore.mechanics"
                optionLabel="fullName"
                optionValue="id"
                :placeholder="
                t(
                  'workOrders.create.mechanicPlaceholder'
                )
              "
                class="w-full"
            />
            <small v-if="submitted && fieldErrors.mechanic" id="order-mechanic-error" class="field-error" role="alert">{{ t('workOrders.create.validation.mechanic') }}</small>
          </div>

          <div class="field">
            <label for="order-date">
              {{
                t(
                    'workOrders.create.estimatedDate'
                )
              }}
              <span aria-hidden="true"> *</span>
            </label>

            <DatePicker
                inputId="order-date"
                :invalid="submitted && fieldErrors.estimatedDate"
                :aria-describedby="submitted && fieldErrors.estimatedDate ? 'order-date-error' : undefined"
                aria-required="true"
                v-model="form.estimatedDate"
                dateFormat="dd/mm/yy"
                showIcon
                class="w-full"
                :placeholder="
                t(
                  'workOrders.create.datePlaceholder'
                )
              "
            />
            <small v-if="submitted && fieldErrors.estimatedDate" id="order-date-error" class="field-error" role="alert">{{ t('workOrders.create.validation.estimatedDate') }}</small>
          </div>

          <div
              class="field full-width mt-3"
          >
            <label for="order-description">
              {{
                t(
                    'workOrders.create.problemDescription'
                )
              }}
              <span aria-hidden="true"> *</span>
            </label>

            <Textarea
                id="order-description"
                :invalid="submitted && fieldErrors.description"
                :aria-describedby="submitted && fieldErrors.description ? 'order-description-error' : undefined"
                aria-required="true"
                v-model="form.description"
                rows="4"
                class="w-full"
                :placeholder="
                t(
                  'workOrders.create.problemPlaceholder'
                )
              "
            />
            <small v-if="submitted && fieldErrors.description" id="order-description-error" class="field-error" role="alert">{{ t('workOrders.create.validation.description') }}</small>
          </div>
        </div>

        <div class="actions">
          <Button
              :label="t('actions.cancel')"
              severity="secondary"
              text
              @click="cancel"
          />

          <Button
              :label="
              t(
                'workOrders.create.createButton'
              )
            "
              icon="pi pi-check"
              class="primary-btn"
              :loading="
              workOrderStore.loading
            "
              @click="saveOrder"
          />
        </div>
      </template>
    </Card>
  </div>
</template>

<style scoped>
.create-wo-container {
  max-width: 800px;
  padding: 2rem;
  margin: 0 auto;
}

.header-section {
  margin-bottom: 2rem;
}

.header-section h1 {
  margin: 0;
  font-size: 2rem;
  color: #0f172a;
}

.header-section p {
  margin-top: 0.5rem;
  color: #64748b;
}

.form-card {
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.field label {
  font-size: 0.9rem;
  font-weight: 600;
  color: #334155;
}

.field-error {
  color: #b91c1c;
}

.full-width {
  grid-column: 1 / -1;
}

.locked-input {
  opacity: 1 !important;
  color: #64748b !important;
  background-color: #f1f5f9 !important;
  border-color: #e2e8f0 !important;
}

.mt-3 {
  margin-top: 1rem;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  padding-top: 1.5rem;
  margin-top: 2.5rem;
  border-top: 1px solid #e2e8f0;
}

.primary-btn {
  background: #0b1680;
  border: none;
}
</style>
