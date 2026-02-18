<script setup>
import { computed, nextTick, ref } from "vue";

const logoUrl =
  "https://i.etsystatic.com/58528164/r/isla/e46916/81947451/isla_100x100.81947451_k57dxmsb.jpg";
const productImageA =
  "https://i.etsystatic.com/58528164/r/il/f26890/6998118046/il_794xN.6998118046_gbme.jpg";
const productImageB =
  "https://i.etsystatic.com/58528164/r/il/ce0b20/7015188801/il_794xN.7015188801_fnjk.jpg";

const productCards = [
  {
    id: "sunny-skies",
    name: "Sunny Skies",
    note: "Fresh cotton, clean linen, bright air",
    burn: "40 hour burn",
    size: "210g",
    price: 22,
    tag: "Best Seller",
    image: productImageA
  },
  {
    id: "moon-pour",
    name: "Moon Pour",
    note: "Soft musk, warm cream, night bloom",
    burn: "40 hour burn",
    size: "210g",
    price: 24,
    tag: "New",
    image: productImageB
  },
  {
    id: "daybreak",
    name: "Daybreak",
    note: "Citrus peel, vanilla, white cedar",
    burn: "40 hour burn",
    size: "210g",
    price: 23,
    tag: "Gift Pick",
    image: productImageA
  },
  {
    id: "cotton-ritual",
    name: "Cotton Ritual",
    note: "Powdered cotton, jasmine, clean wood",
    burn: "40 hour burn",
    size: "210g",
    price: 21,
    tag: "Limited",
    image: productImageB
  }
];

const testimonials = [
  {
    quote:
      "The scent throw is perfect: strong enough to feel the room, never overpowering.",
    name: "Jade M.",
    meta: "Repeat customer",
    rating: 5
  },
  {
    quote:
      "Packaging looked premium right out of the box. I sent two as gifts and both were loved.",
    name: "Liam P.",
    meta: "Gift buyer",
    rating: 5
  },
  {
    quote:
      "Clean burn and gorgeous label design. It feels boutique without the boutique markup.",
    name: "Ari T.",
    meta: "Home styling fan",
    rating: 4
  }
];

const posts = [
  {
    title: "How To Layer Candle Scents Room-by-Room",
    blurb: "A practical guide to creating a house-wide scent story without clashing notes.",
    date: "Jan 14"
  },
  {
    title: "Soy Wax Care: 5 Mistakes That Shorten Burn Time",
    blurb: "Simple wick and burn-discipline rules that extend life and improve fragrance.",
    date: "Feb 02"
  },
  {
    title: "Inside Uneclipse: From Pour Bench To Label",
    blurb: "A behind-the-scenes look at how each jar is poured, cured, and packed.",
    date: "Feb 11"
  }
];

const journalEntries = [
  {
    title: "How To Make Your Candle Last Longer",
    date: "March 2, 2026",
    category: "Candle Care",
    readTime: "5 min read",
    excerpt:
      "A clean first burn and consistent wick care can add hours of life to each jar.",
    body: [
      "Let your first burn reach a full melt pool edge to edge. This prevents tunneling and keeps later burns even.",
      "Trim your wick to about 1/4 inch before each light. It keeps flame height controlled and reduces soot on the jar.",
      "Avoid placing candles near active vents or open windows, where drafts can cause uneven burning and fragrance loss."
    ]
  },
  {
    title: "Choosing Scents By Room Type",
    date: "March 8, 2026",
    category: "Styling",
    readTime: "4 min read",
    excerpt:
      "Different spaces respond best to different fragrance families depending on mood and traffic.",
    body: [
      "Bedrooms usually pair best with soft notes like cotton, lavender, and warm cream for a calm wind-down feel.",
      "For kitchens and dining rooms, clean citrus and herbal profiles keep the space bright without feeling heavy.",
      "Living rooms can support richer blends such as cedar and vanilla where candles are part of the atmosphere and hosting."
    ]
  },
  {
    title: "Behind The Pour: Small-Batch Process",
    date: "March 14, 2026",
    category: "Brand Story",
    readTime: "6 min read",
    excerpt:
      "From scent testing to final cure, each batch follows a repeatable process designed for clean burn and strong throw.",
    body: [
      "Every fragrance is tested in pilot pours first to dial in wick size, fragrance load, and hot throw before release.",
      "After pouring, jars cure in controlled conditions so wax and fragrance can bind properly and perform consistently.",
      "Final checks include label alignment, vessel finish, and packaging fit before each order is packed for shipment."
    ]
  }
];

const activePage = ref("home");
const cart = ref([]);
const basketPulse = ref(false);
const showToast = ref(false);
const toastMessage = ref("");
let toastTimer;

const basketCount = computed(() => cart.value.reduce((sum, item) => sum + item.qty, 0));
const subtotal = computed(() => cart.value.reduce((sum, item) => sum + item.qty * item.price, 0));

const money = (value) => `$${value.toFixed(2)}`;
const stars = (count) => "★".repeat(count) + "☆".repeat(5 - count);

function addToBasket(product) {
  const existing = cart.value.find((item) => item.id === product.id);
  if (existing) {
    existing.qty += 1;
  } else {
    cart.value.push({ ...product, qty: 1 });
  }

  basketPulse.value = false;
  requestAnimationFrame(() => {
    basketPulse.value = true;
  });

  toastMessage.value = `${product.name} added to basket`;
  showToast.value = true;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => {
    showToast.value = false;
    basketPulse.value = false;
  }, 1600);
}

function increaseQty(id) {
  const item = cart.value.find((entry) => entry.id === id);
  if (item) item.qty += 1;
}

function decreaseQty(id) {
  const item = cart.value.find((entry) => entry.id === id);
  if (!item) return;
  if (item.qty === 1) {
    cart.value = cart.value.filter((entry) => entry.id !== id);
    return;
  }
  item.qty -= 1;
}

function removeItem(id) {
  cart.value = cart.value.filter((entry) => entry.id !== id);
}

function navigateTo(sectionId) {
  activePage.value = "home";
  nextTick(() => {
    document.getElementById(sectionId)?.scrollIntoView({ behavior: "smooth", block: "start" });
  });
}
</script>

<template>
  <div class="site">
    <div class="noise"></div>
    <header class="topbar">
      <a class="brand" href="#" @click.prevent="navigateTo('shop')">
        <span class="brand-mark">
          <img :src="logoUrl" alt="Uneclipse Candles logo" />
        </span>
        <span class="brand-text">
          <strong>Uneclipse</strong>
          <small>Candles</small>
        </span>
      </a>

      <nav class="menu">
        <button type="button" @click="navigateTo('shop')">Shop</button>
        <button type="button" @click="navigateTo('story')">Story</button>
        <button type="button" @click="navigateTo('reviews')">Reviews</button>
        <button type="button" @click="activePage = 'journal'">Journal</button>
      </nav>

      <div class="topbar-actions">
        <button
          type="button"
          class="basket-btn"
          :class="{ pulse: basketPulse }"
          @click="activePage = 'basket'"
        >
          Basket ({{ basketCount }})
        </button>
        <a
          href="https://www.etsy.com/shop/uneclipsecandles/?etsrc=sdt"
          target="_blank"
          rel="noopener noreferrer"
          class="menu-cta"
        >
          Etsy Store
        </a>
      </div>
    </header>

    <template v-if="activePage === 'home'">
      <section class="hero">
        <div>
          <p class="kicker">Hand-Poured Soy Wax Candles</p>
          <h1>Uneclipse Candles, reimagined as a full online brand experience.</h1>
          <p class="lede">
            This mockup shows what a dedicated ecommerce site could look like beyond Etsy: branded
            storefront, story-first content, testimonials, and a journal for organic growth.
          </p>
          <div class="hero-actions">
            <a href="#shop" class="btn btn-solid">Browse Collection</a>
            <button type="button" class="btn btn-outline" @click="activePage = 'journal'">
              Read The Journal
            </button>
          </div>
        </div>
        <div class="hero-art">
          <div class="hero-photo-frame">
            <img :src="productImageA" alt="Uneclipse Sunny Skies candle" class="hero-photo" />
          </div>
        </div>
      </section>

      <main>
        <section id="shop" class="section">
          <div class="section-head">
            <p class="kicker">Storefront</p>
            <h2>Featured products</h2>
          </div>
          <div class="products">
            <article v-for="item in productCards" :key="item.id" class="product">
              <span class="tag">{{ item.tag }}</span>
              <img :src="item.image" :alt="`${item.name} candle product photo`" class="product-image" />
              <h3>{{ item.name }}</h3>
              <p>{{ item.note }}</p>
              <div class="meta">
                <span>{{ item.size }}</span>
                <span>{{ item.burn }}</span>
              </div>
              <div class="product-bottom">
                <strong class="price">{{ money(item.price) }}</strong>
                <button type="button" @click="addToBasket(item)">Add to basket</button>
              </div>
            </article>
          </div>
        </section>

        <section id="story" class="section feature-split">
          <div>
            <p class="kicker">Brand Story</p>
            <h2>From Etsy favorite to standalone candle house</h2>
            <p>
              The concept here keeps the handmade trust from Etsy while expanding into a modern
              direct storefront with upsells, bundles, and customer accounts.
            </p>
          </div>
          <ul>
            <li>Collections by mood, season, and room type</li>
            <li>Subscription flow for monthly scent drops</li>
            <li>Checkout-ready product education and burn-care content</li>
          </ul>
        </section>

        <section id="reviews" class="section">
          <div class="section-head">
            <p class="kicker">Testimonials</p>
            <h2>What buyers say</h2>
          </div>
          <div class="testimonials">
            <article v-for="review in testimonials" :key="review.name">
              <p class="stars">{{ stars(review.rating) }}</p>
              <p>"{{ review.quote }}"</p>
              <h3>{{ review.name }}</h3>
              <small>{{ review.meta }}</small>
            </article>
          </div>
        </section>

        <section id="journal" class="section">
          <div class="section-head">
            <p class="kicker">Blog / SEO</p>
            <h2>Journal</h2>
          </div>
          <div class="posts">
            <article v-for="post in posts" :key="post.title">
              <small>{{ post.date }}</small>
              <h3>{{ post.title }}</h3>
              <p>{{ post.blurb }}</p>
              <a href="#" @click.prevent="activePage = 'journal'">Read article</a>
            </article>
          </div>
        </section>

        <section class="section cta">
          <h2>Ready to turn this concept into a revenue-ready storefront?</h2>
          <p>
            I can deliver the full build with Stripe checkout, a CMS-powered journal, and a smooth
            customer experience from first click to repeat order.
          </p>
          <p>Any questions? Drop me a hello at nick@fronseva.io 👋🙂</p>
        </section>
      </main>
    </template>

    <section v-else-if="activePage === 'journal'" class="journal-page">
      <div class="section-head journal-head">
        <p class="kicker">Journal</p>
        <h2>Notes from the Uneclipse studio</h2>
      </div>
      <div class="journal-grid">
        <article v-for="entry in journalEntries" :key="entry.title" class="journal-entry">
          <div class="journal-meta">
            <span>{{ entry.category }}</span>
            <span>{{ entry.date }}</span>
            <span>{{ entry.readTime }}</span>
          </div>
          <h3>{{ entry.title }}</h3>
          <p class="journal-excerpt">{{ entry.excerpt }}</p>
          <div class="journal-body">
            <p v-for="paragraph in entry.body" :key="paragraph">{{ paragraph }}</p>
          </div>
        </article>
      </div>
    </section>

    <section v-else class="basket-page">
      <div class="section-head basket-head">
        <p class="kicker">Checkout</p>
        <h2>Your basket</h2>
      </div>

      <div v-if="cart.length" class="basket-layout">
        <div class="basket-items">
          <article v-for="item in cart" :key="item.id" class="basket-item">
            <img :src="item.image" :alt="`${item.name} basket image`" />
            <div>
              <h3>{{ item.name }}</h3>
              <p>{{ item.note }}</p>
              <strong>{{ money(item.price) }}</strong>
            </div>
            <div class="qty-controls">
              <button type="button" @click="decreaseQty(item.id)">-</button>
              <span>{{ item.qty }}</span>
              <button type="button" @click="increaseQty(item.id)">+</button>
            </div>
            <button type="button" class="remove" @click="removeItem(item.id)">Remove</button>
          </article>
        </div>
        <aside class="basket-summary">
          <h3>Order summary</h3>
          <div>
            <span>Items</span>
            <strong>{{ basketCount }}</strong>
          </div>
          <div>
            <span>Subtotal</span>
            <strong>{{ money(subtotal) }}</strong>
          </div>
          <button type="button">Proceed to checkout</button>
          <button type="button" class="back-link" @click="activePage = 'home'">Continue shopping</button>
        </aside>
      </div>

      <div v-else class="basket-empty">
        <p>Your basket is empty.</p>
        <button type="button" class="btn btn-solid" @click="activePage = 'home'">Browse candles</button>
      </div>
    </section>

    <div v-if="showToast" class="basket-toast">{{ toastMessage }}</div>
  </div>
</template>
