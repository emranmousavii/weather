<template>
    <div>
        <div>
        <div class="navbar bg-black/90 text-white ">
            <div class="navbar max-w-screen-lg mx-auto">
  <div class="navbar-start">
    <div class="flex items-center gap-x-2">
        <img src="/public/icon.jpg" class="w-[30px]" alt="">
        <a class=" text-3xl font-bold ">weather</a>
        <lightdark></lightdark>
    </div>
  </div>

  <div class="navbar-end relative text-black">


    <!-- <input type="text" placeholder="search..." @input="onInput()"  v-model="search" class="input h-[34px] focus:outline-none"> -->
    <div>
            <input type="text" v-model="search" @input="onInput()" placeholder="city name..."   
          class="input input-primary cursor-pointer focus:outline-none h-[34px] sm:w-sm  bg-white">


          </div>

  </div>
</div>
</div>

<div  class="max-w-screen-lg mx-auto p-5 h-[400px] bg-base-300 mt-10 rounded-box overflow-y-auto  flex flex-col gap-y-5">
    <div v-if="show" v-for="qr in myCity" :key="qr.id" @click="selectCity(qr)" class="mx-10 cursor-pointer  rounded-box flex flex-col p-2 h-[100px]  text-black bg-white">
        <span class="lg:text-lg font-bold h-full">{{ qr.name }}</span>
        <span class="opacity-70 text-sm h-full">{{  qr.region }}</span>
    </div>
    <!-- <div class="text-center mt-[200px]" v-else-if="loading">
          <span  class="loading loading-bars loading-xl "></span>
        </div > -->
    <div v-if="!show">
        <div class="text-center mt-4" v-if="loading">
          <span  class="loading loading-bars loading-xl "></span>
        </div >
        <spec v-else :current="current" :location="location"></spec>

    </div>
    

</div>

 

    </div>
    </div>
</template>

<script>
import Lightdark from '@/components/lightdark.vue';
import Spec from '@/components/spec.vue';

export default {

        data() {
        return {
            API_KEY: 'ccf05ceb2ce64184b36133054250708',
            myCity: [],
            current: {},
            location: {},
            show: true,
            loading: true,
            search:null          
            }
    },
    components: {
        Spec,
        Lightdark
    },
    mounted() {
            
            this.citysearch(this.$route.params.query)
    },
    methods: {
        onInput() {
            if (this.search.trim().length > 1) {

                this.citysearch(this.search)
                this.show = true
                
            }
        },
        selectCity(city) {
            // console.log(city.lat);
            // console.log(city.lon);]
            this.search= city.name
            this.axios.get(`https://api.weatherapi.com/v1/current.json?key=${this.API_KEY}&q=${city.lat},${city.lon}`).then((response) => {

                console.log(response);
                this.current=response.data.current
                this.location = response.data.location
                this.show = false
                setTimeout(() => {
                    this.loading = false

                }, 2000);

                

          
                
            }).catch((error) => {
                
            })
        },
        citysearch(name) {
            this.show = true
            // this.loading=true

            this.axios.get(`https://api.weatherapi.com/v1/search.json?key=${this.API_KEY}&q=${name}`).then((response) => {
                console.log(response.data);
                this.myCity = response.data
               
           


                
            }).catch((error) => {
                
            })
        }
            
        },
        
    }
</script>

