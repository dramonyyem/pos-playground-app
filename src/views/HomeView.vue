<script setup>
import { computed, onMounted, ref } from 'vue';

const products = ref([]);
const cart = ref([]);
const format = new Date();

const date = format.getFullYear() + '-' +
  String(format.getMonth() + 1).padStart(2, '0') + '-' +
  String(format.getDate()).padStart(2, '0');

const search = ref("");
const checkActive = ref("");

const formatCurrency = (item) => {
  return item.toLocaleString("en-US", {style:"currency", currency:"USD"});
};
const dataProduct = ref([
  {
    _id: 1,
    name: "drink",
    price: 20,
    createdAt: date,
    category: "drink",
  },
  {
    _id: 2,
    name: "food 1",
    price: 30,
    createdAt: date,
    category: "food",

  },
  {
    _id: 3,
    name: "desert",
    price: 30,
    createdAt: date,
    category: "desert",
  },
  {
    _id: 4,
    name: "food 2",
    price: 30,
    createdAt: date,
    category: "food",

  },
]);
const data = async() => {
  try {
    const res = await fetch("http://localhost:3000/api/products");
    products.value = await res.json();
  } catch (error) {
    console.log(error);
    products.value = dataProduct.value;
  }
}
const filterProduct = computed(() => {
  return products.value.filter(p => p.name.toLowerCase().includes(search.value.toLowerCase()));
});
const selectCate = (category) => {
  const  data = dataProduct.value.filter(p => p.category === category);
  products.value = data;
  checkActive.value = category;
  if(category == ""){
      products.value = dataProduct.value;

  }
}
const addCart = (item) =>{
  const checkCartItem = cart.value.find(p => p.id === item);
  if(!checkCartItem){
    cart.value.push({id:item , qty: 1});
  }else{
    checkCartItem.qty += 1;
  }
}
const removeCart = (item) => {
  const checkCartItem = cart.value.find(p => p.id === item);
  if(checkCartItem.qty != 0){
    if(checkCartItem){
      checkCartItem.qty -= 1;
    }
  }
  cart.value = cart.value.filter(c => c.qty !== 0);
}
const displayQty = (id) => {
  return computed(() => {
    const findCartItem = cart.value.find(p => p.id === id);
    return findCartItem ? findCartItem.qty : 0;
  });
}
const displayName = (id) => {
  return computed(() => {
    const findCartItem = dataProduct.value.find(p => p._id === id);
    return findCartItem ? findCartItem.name : "-";
  });
}
const totalItemQty = () => {
  return computed(() => {
    return cart.value.reduce((sum, item) => sum + item.qty, 0);
  });
}

const findPrice = (id) => {
  return computed(() => {
    const findCartItem = dataProduct.value.find(p => p._id === id);
    return findCartItem ? findCartItem.price : 0;
  });
}
const totalItemPrice = () => {
  return computed(() => {
    return cart.value.reduce((sum, item) => sum + findPrice(item.id).value*item.qty, 0);
  });
}
const taxTotal = () => {
  return computed(() => {
    const total = totalItemPrice();
    return total.value*0.1;
  });
}
const checkCondition = (item) => {
  return checkActive.value === item;
}
onMounted(()=> {
  data();
});
</script>

<template>
  <main>
    <div class="w-full mx-auto">
        <div class="flex">
          <div class="bg-gray-100 h-screen w-[1500px] p-[25px]">
            <div class="flex justify-between">
              <div class="m-3">
                 <h1>
                  Choose Menu
                </h1>
              </div>
              <div>
                <div class="px-2 py-1 bg-white rounded-lg my-2">
                  <input type="text" placeholder="Search Dishes ..." v-model="search">
                </div>
              </div>
            </div>
            <div class="flex">
              <div class="w-[350px] h-[850px] overflow-auto">
                <div class="m-2">
                  <div :class="`${checkCondition('') ? 'bg-purple-500 text-white' : 'bg-white' } hover:bg-purple-500 hover:text-white cursor-pointer  w-full h-[150px] rounded-lg mt-3`" @click="selectCate('')">
                    <div class="p-3 ">
                      All Menu
                    </div>
                  </div>
                  <div :class="`${checkCondition('food') ? 'bg-purple-500 text-white' : 'bg-white' } hover:bg-purple-500 hover:text-white cursor-pointer w-full h-[150px] rounded-lg mt-3`" @click="selectCate('food')" >
                    <div class="p-3 ">
                      Food
                    </div>
                  </div>
                  <div :class="`${checkCondition('drink') ? 'bg-purple-500 text-white' : 'bg-white' } hover:bg-purple-500 hover:text-white cursor-pointer w-full h-[150px] rounded-lg mt-3`" @click="selectCate('drink')">
                    <div class="p-3 ">
                      Drink
                    </div>
                  </div>
                  <div :class="`${checkCondition('desert') ? 'bg-purple-500 text-white' : 'bg-white' } hover:bg-purple-500 hover:text-white cursor-pointer w-full h-[150px] rounded-lg mt-3`" @click="selectCate('desert')">
                    <div class="p-3 ">
                      Desert
                    </div>
                  </div>
                </div>
              </div>
              <div class="w-full h-[850px] overflow-auto">
                <div class="mt-3">
                  <div class="pl-4">
                    <div class="ml-4 grid grid-cols-3 gap-6">
                      <div v-for="(item,index) in filterProduct" :key="index" class="bg-white h-[400px] w-full rounded-lg border-1 border-purple-500">
                        <div class="py-2 w-9/10 mx-auto mt-3 h-[210px] rounded-lg" style="background-image: url('https://img.freepik.com/free-photo/padthai-shrimp-black-bowl-with-eggs-spring-onion-seasoning-wooden-table_1150-21116.jpg?t=st=1753944371~exp=1753947971~hmac=6c97dd61f79b8813d386f7e7f9b72212d8868d676df0bb547642695e26d18485&w=324');">
                          <div class="bg-red-500 w-3/10 text-center mx-2 text-white rounded-[10px] text-[14px]">
                            New !!!
                          </div>
                        </div>
                        <div class="px-4 mt-2 w-full h-[40px] text-[20px]">
                          <div class="px-2">

                            {{ item.name }}
                          </div>
                          <div class="text-gray-500 px-2">
                            {{ item.createdAt }}
                          </div>
                        </div>
                        <div class="w-full h-[130px] flex items-end p-4">
                          <div class="w-full flex items-center justify-between ">
                            <div class="text-red-500 text-[30px]">
                              {{ formatCurrency(item.price) }}
                            </div>
                            <div class="px-4 py-2 mb-2 flex items-center text-center text-white bg-purple-500 rounded-[20px]">
                              <button @click="addCart(item._id)">
                                <svg xmlns="http://www.w3.org/2000/svg" width="25" height="25" fill="currentColor" class="bi bi-plus-circle hover:text-yellow-400" viewBox="0 0 16 16">
                                  <path d="M8 15A7 7 0 1 1 8 1a7 7 0 0 1 0 14m0 1A8 8 0 1 0 8 0a8 8 0 0 0 0 16"/>
                                  <path d="M8 4a.5.5 0 0 1 .5.5v3h3a.5.5 0 0 1 0 1h-3v3a.5.5 0 0 1-1 0v-3h-3a.5.5 0 0 1 0-1h3v-3A.5.5 0 0 1 8 4"/>
                                </svg>
                              </button>
                              <div class="mx-2">
                                {{ displayQty(item._id) }}
                              </div>
                              <button @click="removeCart(item._id)">
                                <svg xmlns="http://www.w3.org/2000/svg" width="25" height="25" fill="currentColor" class="bi bi-dash-circle hover:text-yellow-400" viewBox="0 0 16 16">
                                  <path d="M8 15A7 7 0 1 1 8 1a7 7 0 0 1 0 14m0 1A8 8 0 1 0 8 0a8 8 0 0 0 0 16"/>
                                  <path d="M4 8a.5.5 0 0 1 .5-.5h7a.5.5 0 0 1 0 1h-7A.5.5 0 0 1 4 8"/>
                                </svg>
                              </button>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="p-4 w-[400px]" >
            <div class="text-[25px]">
              My Store
            </div>
            <div class="mt-2">
              Order No. / Payroll
            </div>
            <div class="mt-2">
              Current Date : {{ date }}
            </div>
            <div class="mt-2 w-full">
              <hr class="border-1 border-gray-200">
            </div>

            <div v-if="cart.length != 0">
              <div class="mt-2 text-[25px]">
                Order Detail
              </div>
              <div class="mt-2" v-for="(item, index) in cart" :key="index">
                {{ displayName(item.id) }}
                <div>
                  x{{ item.qty }}
                </div>
                <div>
                  Note: -
                </div>
                <div class="mt-2 w-full">
                  <hr class="border-1 border-gray-200">
                </div>
              </div>
              <div class="mt-4 px-4">
               <div class="flex justify-between">
                <div>
                  item x {{ totalItemQty() }}
                </div>
                <div>
                 {{ formatCurrency(totalItemPrice().value) }}
                </div>
               </div>
               <div class="flex justify-between">
                <div>
                  tax (10%)
                </div>
                <div>
                  {{ formatCurrency(taxTotal().value) }}
                </div>
               </div>

              </div>
               <div class="flex justify-between items-center mt-[20px] bg-purple-500 px-2 py-4 rounded-lg text-white">
                  <div class="text-[20px]">
                    {{ formatCurrency(taxTotal().value + totalItemPrice().value) }}
                  </div>
                  <a href="https://dramonyyem.github.io/yem-daramony/" target="_blank">
                    Proceed to Order
                  </a>
               </div>
            </div>
            <div class="text-center mt-4" v-else>
              No Order Item
            </div>
          </div>
          <!-- <div v-for="(item, index) in products" :key="index" class="bg-green-200 hover:bg-pink-200 w-full">
            <RouterLink :to="`/product/${item._id}`">
              <h1 class="w-8/10">
                {{ item._id }}
              </h1>
              <div>
                {{ item.name }}
              </div>
            </RouterLink>
          </div> -->
        </div>
    </div>
    <!-- <div class="w-full h-screen bg-green-200 flex items-end justify-center">
      <div class="pb-[20px]">
        <div class="bg-white w-[500px] h-[80px] rounded-[20px]">

        </div>
      </div>
    </div> -->
    <!-- <ul >
      <li v-for="(item, index) in products" :key="index">
        {{ item._id }}
      </li>
    </ul> -->
  </main>
</template>
