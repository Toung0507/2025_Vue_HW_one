<script setup>
import { inject } from 'vue';

const props = defineProps({
  products: {
    type: Array,
    required: true,
  },
})

const emit = defineEmits(['add-product-cart']);

const handleAddClick = (product) => {
  emit("add-product-cart", product);
  showNotification(`商品 ${product.name} 成功加入購物車`, 'success');
}

const showNotification = inject('showNotification');

</script>

<template>
  <div class="col-md-8">
    <h2 class="mb-3">商品列表</h2>
    <div class="row">
      <div class="col-md-4 mb-4" v-for="product in products" :key="product.id">
        <div class="card h-100">
          <img :src=product.imgUrl class="card-img-top">
          <div class="card-body">
            <h5 class="card-title">{{ product.name }}</h5>
            <p class="card-text">{{ product.des }}</p>
            <p class="fw-bold text-primary">$ {{ product.price }}</p>
            <button class="btn btn-success w-100" @click.prevent="handleAddClick(product)"> 加入購物車 </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>