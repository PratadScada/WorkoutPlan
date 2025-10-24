<script setup>
defineProps({
    handleChangeDisplay: Function
});
</script>

<template>
    <section id="welcome">
        <div class="benefits">
            <h2>Complete this program<br/>if you want to...</h2>
            <div>
                <p>✅ Follow a simple program with proven results.</p>
                <p>✅ Get fit, healthy, strong and absolutely shredded.</p>
                <p>✅ Learn more about gym, training and technique.</p>        
            </div>
        </div>
        <div>
            <h3>THe Training Plan</h3>
            <p>This training plan follows a structure known as the 
            <strong>Bro Split</strong>.</p>
            <h5><i>Push &rarr; Pull &rarr; Legs &rarr; Repeat</i></h5>
        </div>
        <div class="card challenge">
            <h3>Your Challenge</h3>
            <p>Complete all 12 weeks of the program, following the training plan as closely as possible.</p>
            <p>Do you accept?</p>
            <button @click="() => handleChangeDisplay(2)">I'm in &rarr;</button>
        </div>
    </section>
</template>

<style scoped>
    #welcome,
    .challenge,
    .benefits {
        display: flex;
        flex-direction: column;
    }
    #welcome {
        gap: 1.5rem;
        
    }

    .benefits div {
        gap: 0.5rem;
    }

    .challenge {
        gap: 0.5rem;
    }

    @media (min-width: 640px) {
        #welcome {
            gap:2rem;
            padding:1rem;
        }
        .benefits{
           gap:1rem;
        }
    }
</style>
