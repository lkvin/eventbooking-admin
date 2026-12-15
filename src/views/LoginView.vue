<script setup lang="ts">
    import { ref, type Ref} from 'vue';
    const OTPsent : Ref = ref(false);

    function sendOTP (){
        OTPsent.value = true;
    }
</script>


<template>
    <div class="min-h-screen flex items-center justify-center">
        <div class="bg-[#232730] p-8 rounded-xl">
            <p class="text-xs font-bold text-[#A5B5FF] ">EVENTBOOKING ADMIN</p>
            <h1 class="text-white text-3xl mb-1">Admin sign in</h1>
            <p class="text-gray-400 mb-2">only admin can sign in this page</p>
            <form @submit.prevent>
                <label for="Phone number" class="text-s text-white ">Phone number</label>
                <input type="text" class="mt-1 w-full px-4 py-2 border rounded-lg text-gray-200 border-gray-200 focus:outline-none" placeholder="0123456789">
                <button class="w-full text-white mt-4 mb-2 pt-3 pb-3 text-center bg-[#2f4bd8] rounded-xl cursor-pointer"
                        @click="sendOTP"
                >Send OTP
                </button>
            </form>
            <Transition name="fade">
                <form @submit.prevent class="mt-4" v-if = "OTPsent">
                    <label for="Phone number" class="text-s text-white ">Phone number</label>
                    <input type="text" class="mt-1 w-full px-4 py-2 border rounded-lg text-gray-200 border-gray-200 focus:outline-none" placeholder="123456">
                    <button class="w-full text-white mt-4 mb-2 pt-3 pb-3 text-center bg-[#2f4bd8] rounded-xl cursor-pointer"
                    >Verify OTP
                    </button>
                </form>
            </Transition>
        </div>
    </div>
</template>
<style>
.fade-enter-active,
.fade-leave-active {
    transition: all 1s ease;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
    transform: translateY(10px);
}

.fade-enter-to,
.fade-leave-from {
    opacity: 1;
    transform: translateY(0);
}
</style>
