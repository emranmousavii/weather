<template>
  <div class="">
    <div class="relative h-[420px]">
      <div class="absolute w-full h-full  ">
        <div class=" max-w-screen-xl h-fit mx-auto">
            <div class="navbar  ">
  <div class="navbar-start">
    
    <div class="flex items-center gap-x-2">
        <img src="/public/icon.jpg" class="w-[30px] sm:w-[35px] lg:w-[40px]" alt="">
        <a class="text-2xl sm:text-2xl lg:text-3xl font-bold inline">weather</a>

        <Lightdark></Lightdark>

    </div>

  </div>

  <div class="dropdown navbar-end">
      <div tabindex="0" role="button" class="btn btn-ghost ">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"> <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h8m-8 6h16" /> </svg>
      </div>
      
      <ul
        tabindex="0"
        class="menu menu-sm dropdown-content bg-base-100 rounded-box z-1 mt-3 w-52 p-2 shadow">
        <li><a>Item 1</a></li>
        <li>
          <a>Parent</a>
          <ul class="p-2">
            <li><a>Submenu 1</a></li>
            <li><a>Submenu 2</a></li>
          </ul>
        </li>
        <li><a>Item 3</a></li>
      </ul>
    </div>
</div>
        </div>
        <div class="flex   justify-center mt-20  gap-x-2">
          <div>
            <div v-if="showError"  class="alert alert-error">
  <svg @click="remove()" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 shrink-0 stroke-current cursor-pointer" fill="none" viewBox="0 0 24 24">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z" />
  </svg>
  <span>\Please enter the city name!</span>
</div>

<div class="flex gap-x-2">
  <input type="text" placeholder="city name..." @keyup.enter="sendquery()"   v-model="search" 
   class="input input-primary cursor-pointer focus:outline-none w-[300px] sm:w-[400px] lg:w-[500px] ">
   <button class="btn btn-primary"  @click="dosearch()">search</button>
          </div>

          </div>

          

        </div>

      </div>

      <img src="/public/1920x450.jpg" class="object-cover h-full"  alt="">


    </div>


  </div>
</template>

<script>
import Lightdark from './lightdark.vue';


export default {
  components: {
    Lightdark
  },
    data() {
        return {
          search: '',
          showError:false
        }
    },
    methods: {
        dosearch() {
        this.search 
        if (this.search.trim()) {
          this.send(this.search)
          this.showError = false

        } else {
          this.showError=true
        }


      },
      send(send) {
        this.$router.push({ name: 'search', params: { query:send} });  

          
        },
      sendquery() {
        if (this.search.trim()) {
          this.send(this.search)
          this.showError = false

        } else {
          this.showError = true
        }
      },
      remove() {
        this.showError = false
      }
        
    },
    
        
        
    }
</script>

