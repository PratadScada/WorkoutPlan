<script setup>
    import Grid from '../Grid.vue'
    import {gymHealthFacts} from '../../utils'
    
    const randomNumber = Math.floor(Math.random() * gymHealthFacts.length)
    const todayFacts = gymHealthFacts[randomNumber];
    const props = defineProps({
        handleSelectWorkout: Function,
        firstIncompleteWorkoutIndex: Number,
        handleResetPlan: Function
    });
</script>

<template>
    <section id="dashboard">
        <div class="card tip-container">
            <h2>Welcome Peter</h2>
            <div>
                <p class="tip"><strong>💡 Tip of the day:</strong><br/>{{todayFacts}}</p>
            </div>
            <button @click="() => handleSelectWorkout(firstIncompleteWorkoutIndex < 0 ? 0 : firstIncompleteWorkoutIndex)">Start Workout &rarr;</button>
        </div>
        <Grid v-bind="props"/>
    </section>
</template>

<style scoped>
    .tip-container,
    .tip-container div ,
    #dashboard{
        display: flex;
    }

    .tip-container,
    #dashboard {
        flex-direction: column;
    }

    #dashboard {
        gap: 2rem;
    }

    .tip-container{
        gap: 0.5rem;
    }

    @media (min-width: 640px) {
        .tip-container{
            padding: 1rem;
        }
    }
</style>
