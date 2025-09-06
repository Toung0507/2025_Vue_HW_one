<script setup>
import { inject, computed } from 'vue';

const props = defineProps({
  carts: {
    type: Array,
    required: true,
  },
})

const totalPrice = computed(() =>
  props.carts.reduce((sum, item) => sum + item.price * item.quantity, 0)
);

const emit = defineEmits(['del-product-cart']);

const handleDelClick = (product) => {
  emit('del-product-cart', product);
  showNotification(`商品 ${product.name} 已移除購物車`, 'danger');
}

const showNotification = inject('showNotification');

</script>

<template>
  <div class="col-md-4">
    <h2 class="mb-3">購物車</h2>
    <div v-if="carts.length === 0" class="text-center fw-bold fs-4">
      購物車尚無商品<br>
      快去新增你的心儀物品
    </div>
    <ul class="list-group mb-3" v-if="carts.length > 0">
      <li class="list-group-item d-flex justify-content-between align-items-center" v-for="item in carts"
        :key="item.id">
        <div>
          <h6 class="my-0">{{ item.name }}</h6>
          <small class="text-muted">數量：{{ item.quantity }}</small>
        </div>
        <div>
          <span class="text-muted">${{ item.quantity * item.price }}</span>
          <button class="btn btn-sm btn-outline-danger ms-2" @click.prevent="handleDelClick(item)"> 移除 </button>
        </div>
      </li>
      <p class="fw-bold text-end mt-3 fs-5">總金額：{{ totalPrice }}</p>
    </ul>
  </div>
</template>