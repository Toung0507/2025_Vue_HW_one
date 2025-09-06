<script setup>
import { provide, reactive, ref } from 'vue';
import Notifications from './components/Notifications.vue';
import ProductList from './components/ProductList.vue';
import ShopingCart from './components/ShopingCart.vue';

const products = ref([
  {
    id: 1,
    name: '耳罩式藍牙耳機',
    des: '舒適配戴，支援降噪技術',
    price: 2490,
    imgUrl: 'https://images.unsplash.com/photo-1546435770-a3e426bf472b?q=80&amp;w=2065&amp;auto=format&amp;fit=crop&amp;ixlib=rb-4.1.0&amp;ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'
  },
  {
    id: 2,
    name: '耳罩式彩虹耳機',
    des: '舒適配戴，支援降噪技術',
    price: 1380,
    imgUrl: 'https://images.unsplash.com/photo-1715617133977-aeda55fa2930?q=80&w=763&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'
  },
  {
    id: 3,
    name: '時尚藍牙耳機',
    des: '舒適配戴，支援降噪技術',
    price: 7990,
    imgUrl: 'https://plus.unsplash.com/premium_photo-1677158265072-5d15db9e23b2?q=80&w=764&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'
  },
  {
    id: 4,
    name: '機械式鍵盤',
    des: '紅軸機械鍵盤，打字手感極佳',
    price: 1890,
    imgUrl: 'https://images.unsplash.com/photo-1672292086075-aa75f03ed2a8?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'
  },
  {
    id: 5,
    name: '無線滑鼠',
    des: '靜音按鍵設計，長效電池',
    price: 890,
    imgUrl: 'https://images.unsplash.com/photo-1527814050087-3793815479db?q=80&w=1028&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'
  }
]);

const carts = ref([

]);

const notificationState = reactive({
  message: '',
  isShow: false,
  type: 'success'
});

const showNotification = (message, type) => {

  notificationState.message = message;
  notificationState.type = type;
  notificationState.isShow = true;

  setTimeout(() => {
    notificationState.message = '';
    notificationState.isShow = false;
  }, 3000);
};

provide('notificationState', notificationState);
provide('showNotification', showNotification);

const addCartItem = (product) => {
  const isHaveProduct = carts.value.find((item) => item.id === product.id);
  if (isHaveProduct) {
    isHaveProduct.quantity++;
  }
  else {
    carts.value.push({
      ...product,
      quantity: 1,
    })
  }
};

const delCartItem = (product) => {
  carts.value = carts.value.filter((item) => item.id !== product.id)

  /* 沒有加跟減少，不要有減少數量的感覺比較好一點
  const isHaveProduct = carts.value.find((item) => item.id === product.id);
  if (isHaveProduct.quantity > 1) {
    isHaveProduct.quantity--;
  }
  else {
    carts.value = carts.value.filter((item) => item.id !== product.id)
  }
  */
};

</script>

<template>
  <div id="app" class="container py-4">
    <div class="row">
      <!-- 商品列表區 -->
      <ProductList :products="products" @add-product-cart="addCartItem"></ProductList>

      <!-- 購物車區 -->
      <ShopingCart :carts="carts" @del-product-cart="delCartItem"></ShopingCart>
    </div>

    <!-- 通知元件 -->
    <notifications></notifications>
  </div>
</template>