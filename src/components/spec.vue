<template>

    <div v-if="current && current.condition && location" 
    class=" rounded-box h-[350px] mt-5 bg-base-300 max-w-screen-xl mx-auto  sm:flex  ">
        <div class="p-2   basis-1/2">
            <div class="flex  items-center justify-center">
                <div>
                <img class="w-[100px] object-cover " :src="current.condition.icon" alt="">

            </div>
            <div class="flex flex-col ">
                <span class="text-xl">{{ location.name }}</span>
                <span class="opacity-60">{{ location.region }}</span>
            </div>
            </div>

        </div>
        <div class="basis-1/2 flex flex-wrap p-4 ">
            <div class="basis-1/2 text-center mt-10">
                <span class="text-xl opacity-80 text-center ">Temp: </span>
                <span class="font-bold text-center ">{{ current.temp_c}}</span>
            </div>
            <div class="basis-1/2 text-center mt-10">
                <span class="text-xl opacity-80 text-center ">humidity: </span>
                <span class="font-bold text-center ">{{ current.humidity}}</span>
            </div>
            <div class="basis-1/2 text-center mt-10">
                <span class="text-xl opacity-80 text-center ">feelslike: </span>
                <span class="font-bold text-center ">{{ current.feelslike_c}}</span>
            </div>
            <div class="basis-1/2 text-center mt-10">
                <span class="text-xl opacity-80 text-center ">wind: </span>
                <span class="font-bold text-center ">{{ current.wind_kph}}</span>
            </div>
            <div class="basis-1/2 text-center mt-10">
                <span class="text-xl opacity-80 text-center ">uv: </span>
                <span class="font-bold text-center ">{{ current.uv}}</span>
            </div>
            <div class="basis-1/2 text-center mt-10">
                <span class="text-xl opacity-80 text-center ">cloud: </span>
                <span class="font-bold text-center ">{{ current.cloud}}</span>
            </div>
        </div>


         
    </div>
</template>

<script>
    export default {
    props: ['current', 'location']
        
    }
</script>

