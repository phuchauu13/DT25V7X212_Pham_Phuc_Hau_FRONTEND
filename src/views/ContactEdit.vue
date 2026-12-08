<script>
import ContactForm from "@/components/ContactForm.vue";
import ContactService from "@/services/contact.service.js";

export default {
  components: {
    ContactForm,
  },
  props: {
    id: { type: String, required: true },
  },
  data() {
    return {
      contact: null,
      message: "",
    };
  },
  watch: {
    id: {
      immediate: true,
      handler(id) {
        this.getContact(id);
      },
    },
  },
  methods: {
    async getContact(id) {
      this.contact = null;
      this.message = "";

      try {
        this.contact = await ContactService.get(id);
      } catch (error) {
        console.error(error);

        if (error.response?.status === 404) {
          this.$router.replace({
            name: "notfound",
            params: {
              pathMatch: this.$route.path.split("/").slice(1),
            },
            query: this.$route.query,
            hash: this.$route.hash,
          });
        } else {
          this.message =
            "Không tải được liên hệ. Bạn kiểm tra kết nối Backend nhé.";
        }
      }
    },
    async updateContact(data) {
      this.message = "";

      try {
        await ContactService.update(this.contact._id, data);
        window.alert("Liên hệ được cập nhật thành công.");
        this.$router.push({ name: "contactbook" });
      } catch (error) {
        console.error(error);
        this.message = "Không thể cập nhật liên hệ.";
      }
    },
    async deleteContact() {
      if (!window.confirm("Bạn muốn xóa liên hệ này?")) {
        return;
      }

      this.message = "";

      try {
        await ContactService.delete(this.contact._id);
        this.$router.push({ name: "contactbook" });
      } catch (error) {
        console.error(error);
        this.message = "Không thể xóa liên hệ.";
      }
    },
  },
};
</script>

<template>
  <div class="page">
    <h4>Hiệu chỉnh liên hệ</h4>

    <p v-if="message" class="alert alert-danger" role="alert">
      {{ message }}
    </p>

    <ContactForm
      v-if="contact"
      :contact="contact"
      @submit:contact="updateContact"
      @delete:contact="deleteContact"
    />

    <p v-else-if="!message">Đang tải liên hệ...</p>
  </div>
</template>
