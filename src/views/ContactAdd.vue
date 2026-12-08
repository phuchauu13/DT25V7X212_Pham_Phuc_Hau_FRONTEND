<script>
import ContactForm from "@/components/ContactForm.vue";
import ContactService from "@/services/contact.service.js";

export default {
  components: {
    ContactForm,
  },
  data() {
    return {
      contact: {
        name: "",
        email: "",
        address: "",
        phone: "",
        favorite: false,
      },
      message: "",
    };
  },
  methods: {
    async createContact(data) {
      this.message = "";

      try {
        await ContactService.create(data);
        window.alert("Liên hệ được thêm thành công.");
        this.$router.push({ name: "contactbook" });
      } catch (error) {
        console.error(error);
        this.message = "Không thể thêm liên hệ.";
      }
    },
  },
};
</script>

<template>
  <div class="page">
    <h4>Thêm mới liên hệ</h4>

    <p v-if="message" class="alert alert-danger" role="alert">
      {{ message }}
    </p>

    <ContactForm :contact="contact" @submit:contact="createContact" />
  </div>
</template>
