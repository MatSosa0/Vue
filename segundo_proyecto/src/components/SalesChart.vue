<template>
    <div class="bg-white p-4 rounded-xl shadow-md">
        <apexchart width="100%" height="100%" type="line" :options="chartOptions" :series="series"/>

    </div>
</template>

<script setup>
    import {ref} from "vue";

    const series = ref(
        [
            {
            name: "Ventas",
            data:[10,41,35,51,49,62,69,91,148]
            }
        ]
    )
    const chartOptions = ref(
        {
            chart: {
                id: 'ventas'
            },
            xaxis:{
                categories:['Ene','Feb','Mar','Abr','May','Jun','Jul','Ago','Sep']
            },
            stroke: { 
                curve: 'smooth'
            }
        }
    )

</script>
