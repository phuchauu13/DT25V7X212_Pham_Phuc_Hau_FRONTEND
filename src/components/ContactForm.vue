<script>
import * as yup from "yup";
import { Form, Field, ErrorMessage } from "vee-validate";

export default {
  components: {
    Form,
    Field,
    ErrorMessage,
  },
  props: {
    contact: { type: Object, required: true },
  },
  emits: ["submit:contact", "delete:contact"],
  data() {
    const contactFormSchema = yup.object({
      name: yup
        .string()
        .trim()
        .required("Tên phải có giá trị.")
        .min(2, "Tên phải có ít nhất 2 ký tự.")
        .max(50, "Tên có nhiều nhất 50 ký tự."),
      email: yup
        .string()
        .trim()
        .email("E-mail không đúng.")
        .max(50, "E-mail có nhiều nhất 50 ký tự."),
      address: yup.string().trim().max(100, "Địa chỉ có nhiều nhất 100 ký tự."),
      phone: yup
        .string()
        .trim()
        .matches(/^(03|05|07|08|09)\d{8}$/, {
          message: "Số điện thoại không hợp lệ.",
          excludeEmptyString: true,
        }),
    });

    return {
      contactLocal: {
        name: "",
        email: "",
        address: "",
        phone: "",
        favorite: false,
        ...this.contact,
      },
      contactFormSchema,
    };
  },
  methods: {
    submitContact(values) {
      this.$emit("submit:contact", {
        ...this.contactLocal,
        ...values,
      });
    },
    deleteContact() {
      this.$emit("delete:contact", this.contactLocal._id);
    },
    cancel() {
      this.$router.push({ name: "contactbook" });
    },
  },
};
</script>

<template>
  <Form :validation-schema="contactFormSchema" @submit="submitContact">
    <div class="form-group">
      <label for="name">Tên</label>
      <Field
        id="name"
        name="name"
        type="text"
        class="form-control"
        v-model="contactLocal.name"
      />
      <ErrorMessage name="name" class="error-feedback" />
    </div>

    <div class="form-group">
      <label for="email">E-mail</label>
      <Field
        id="email"
        name="email"
        type="email"
        class="form-control"
        v-model="contactLocal.email"
      />
      <ErrorMessage name="email" class="error-feedback" />
    </div>

    <div class="form-group">
      <label for="address">Địa chỉ</label>
      <Field
        id="address"
        name="address"
        type="text"
        class="form-control"
        v-model="contactLocal.address"
      />
      <ErrorMessage name="address" class="error-feedback" />
    </div>

    <div class="form-group">
      <label for="phone">Điện thoại</label>
      <Field
        id="phone"
        name="phone"
        type="tel"
        class="form-control"
        v-model="contactLocal.phone"
      />
      <ErrorMessage name="phone" class="error-feedback" />
    </div>

    <div class="form-group form-check">
      <input
        id="favorite"
        name="favorite"
        type="checkbox"
        class="form-check-input"
        v-model="contactLocal.favorite"
      />
      <label for="favorite" class="form-check-label">
        <strong>Liên hệ yêu thích</strong>
      </label>
    </div>

    <div class="form-group">
      <button type="submit" class="btn btn-primary">Lưu</button>

      <button
        v-if="contactLocal._id"
        type="button"
        class="ml-2 btn btn-danger"
        @click="deleteContact"
      >
        Xóa
      </button>

      <button type="button" class="ml-2 btn btn-secondary" @click="cancel">
        Thoát
      </button>
    </div>
  </Form>
</template>

<style scoped>
@import "@/assets/form.css";
</style>
