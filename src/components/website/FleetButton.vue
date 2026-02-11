<script setup>
import { defineProps } from 'vue';
defineProps({
  title: {
    type: String,
    require: true,
    default: 'Our Fleet'
  }
});
</script>

<template>
  <!-- wrapper gets the exact tint you asked for -->
  <div
    class="flex items-center justify-center gap-3 w-[65%] sm:w-[23%] mx-auto bg-[#A3A3A333] px-6 py-2 rounded-full mt-10"
    data-aos="zoom-out-up" data-aos-duration="1200" data-aos-offset="150" data-aos-easing="ease-in-out"
    data-aos-delay="100">
    <img src="@/assets/icons/wesbsite/hero/fleet-car.svg" alt="car icon" class="w-6 h-6 object-contain" />
    <p class="text-lg font-bold text-black whitespace-nowrap">
      {{ title }}
    </p>
  </div>
</template>