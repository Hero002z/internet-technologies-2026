<script lang="ts" setup>
import { formatDate, getImageUrl } from '@/utils';
import axios from 'axios';
import { ref } from 'vue';
import { useRoute } from 'vue-router';


const route = useRoute()
const flight = ref<any>()
axios.get('https://flight.pequla.com/api/flight/' + route.params.id)
    .then(rsp=> flight.value = rsp.data)
</script>

<template>
    <div class="row">
        <div class="card col-12 col-md-6">
            <img :src="getImageUrl(flight)" class="card-img-top" :alt="flight.destination">
            <div class="card-body">
                <h5 class="card-title">{{ flight.destination }}</h5>
                <h6 class="card-subtitle mb-2 text-body-secondary">{{flight.flightNumber}}</h6>

            </div>
            <ul class="list-group list-group-flush">
                <li class="list-group-item">
                    <i class="fa-solid fa-exclamation"></i>{{ flight.id }}
                </li>
                <li class="list-group-item">
                    <i class="fa-solid fa-ankh"></i>{{ flight.flightKey }}
                </li>
                <li class="list-group-item">
                    <i class="fa-regular fa-clock"></i>{{ formatDate(flight) }}
                </li>
                <li class="list-group-item">
                    <i class="fa-solid fa-arrow-right-arrow-left"></i> {{ flight.type.name }}
                </li>
                <li class="list-group-item">
                    <i class="fa-solid fa-plane"></i> {{ flight.plane }}
                </li>
                <li class="list-group-item">
                    <i class="fa-solid fa-eject"></i>{{ flight.terminal }}
                </li>
            </ul>
            <div class="card-body">
                <a href="#" class="card-link">Card link</a>
                <a href="#" class="card-link">Another link</a>
            </div>
        </div>
    </div>
    <div class="row">
        <iframe :src="`https://www.google.com/maps?q=${flight.destination}&output=embed`" width="100%" height="340" style="border:0" loading="lazy" allowfullscreen></iframe>
    </div>
</template>