<template>
    <div class="hero">
        <div class="hero__inner">
            <div class="hero__content">
                <div class="hero__content_text first">
                  <div class="hero__content_text-wrap">
                    <h3 class="h3">Sweet Design</h3>
                    <div class="subtitle">Hello Gen Z</div>
                  </div>
                </div>
                <div class="hero__content_text second">
                  <div class="hero__content_text-wrap">
                    <h3 class="h3">Sticky Web</h3>
                    <div class="subtitle">0% sugar we promise</div>
                  </div>
                </div>
                <div class="hero__image">
                  <img src="/hero__image.png" />
                </div>
                <div class="hero__sticky_web">
                  <img src="/sticky__web_pink.svg" />
                </div>
            </div>

            <AppMarquee class="hero__marquee" />
        </div>
    </div>
</template>

<style lang="scss" scoped>
.hero{
    background: var(--off-white);
    height: 100dvh;
    padding: 1rem;

    &__inner {
        position: relative;

        background: var(--accent-bordeaux);
        height: 100%;
        border-radius: 1rem;

        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
    }

    &__logo-wrap {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;

        display: flex;
        justify-content: center;
        align-items: center;
        padding: 2rem;
    }

    &__content {
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        width: 100%;
        height: 100%;
        padding: 160px 30px;

        &_text{
          z-index: 9;
          display: flex;
          flex-direction: column;
          gap: 16px;
          color: var(--off-white);

          h3{
            max-width: 350px;
            line-height: 100%;
          }

          .subtitle{
            color: var(--color-accent-yellow);
          }
        }
        &_text.second{
          display: flex;
          justify-content: end;
          align-items: end;
        }
    }

    &__image{
      position: absolute;
      bottom: 0;
      left: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      z-index: 2;

      img{
        max-width: 1200px;
      }
    }

    &__sticky_web{
      position: absolute;
      top: 0;
      left: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 90%;
      height: 100%;
      z-index: 1;

      img{
        max-width: 980px;
        max-height: 760px;
      }
    }

    

    &__marquee {
        position: absolute;
        bottom: 48px;
    }
}
</style>