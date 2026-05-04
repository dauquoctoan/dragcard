<template>
  <div id="app" style="height: 400vh;">
		<GameCardsStack
			:cards="visibleCards"
      :auto-play="autoPlayEnabled"
      :auto-play-delay="autoPlayDelay"
			@cardAccepted="handleCardAccepted"
			@cardRejected="handleCardRejected"
			@cardSkipped="handleCardSkipped"
			@hideCard="removeCardFromDeck"
		/>
  </div>
</template>

<script>
import GameCardsStack from './components/GameCardsStack.vue';


export default {
  name: "App",
  components: {
    GameCardsStack
  },

  data() {
    return {
      autoPlayEnabled: true,
      autoPlayDelay: 1200,
      nextCardId: 3,
      visibleCards: [
        { id: 0, label: "Test" },
        { id: 1, label: "Vue.js" },
        { id: 2, label: "Webpack" }
      ]
    };
  },

  methods: {
    handleCardAccepted() {
      console.log("handleCardAccepted");
    },
    handleCardRejected() {
      console.log("handleCardRejected");
    },
    handleCardSkipped() {
      console.log("handleCardSkipped");
    },
    removeCardFromDeck() {
      const removedCard = this.visibleCards.shift();

      if (!removedCard) {
        return;
      }

      this.visibleCards.push({
        id: this.nextCardId++,
        label: removedCard.label
      });
    }
  }
};
</script>

<style lang="scss">
@import "./styles/mixins.scss";

#app {
  font-family: "Avenir", Helvetica, Arial, sans-serif;
  text-align: center;
}
</style>
