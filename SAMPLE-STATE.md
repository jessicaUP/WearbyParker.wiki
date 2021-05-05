***
##### [WEARBY PARKER](https://github.com/jessicaUP/WearbyParker/wiki) || [WARBY PARKER](https://www.warbyparker.com/)
***

# SAMPLE STATE

```js
{
   entities: {
      users: {
         1: {
            id: 1,
            first_last_name: "Jessica Uphoff",
            email: "jess@uphoff.com"
         },
         2: {
            id: 2,
            first_last_name: "Nick Missel",
            email: "nick@missel.com"
         }
      },

      addresses: {
         1: {
            id: 1,
            user_id: 1,
            first_name: "Jessica",
            last_name: "Uphoff",
            street_address: "59 Orient Ave",
            apt_suite: "5A",
            state: "New York",
            zip_code: "11211",
            country: "United States",
            phone_number: 12345678
         },
         2: {
            id: 2,
            user_id: 2,
            first_name: "Nick",
            last_name: "Missel",
            street_address: "95 Wall Street",
            apt_suite: "1203",
            state: "New York",
            zip_code: "10001",
            country: "United States",
            phone_number: 87654321
         }
      },
      
      products: {
         1: {
            id: 1,
            name: "Butler",
            color_name: "Teal Tortoise",
            details: "Butler is a studious shape that would look right at home in a private library",
            price: 95
         },
         2: {
            id: 2,
            name: "Percey",
            color_name: "Striped Sassafras",
            details: "Percey, one of our tried-and-true classics, gets slightly revamped with Low Bridge Fit construction.",
            price: 95
         }
      },

      gender: {
         1: {
            id: 1,
            gender: "women"
         },
         2: {
            id: 2,
            gender: "men"
         }
      },

      product_gender: {
         1: {
            id: 1,
            product_id: 1,
            gender_id: 1
         }
      },


      frame_width: {
         1: {
            id: 1,
            frame_width: "extra narrow"
         },
         2: {
            id: 2,
            frame_width: "narrow"
         }
      },

      product_frame_width: {
         1: {
            id: 1,
            product_id: 13,
            frame_width_id: 3
         }
      },

      shape: {
         1: {
            id: 1,
            shape: "round"
         },
         2: {
            id: 2,
            shape: "cat-eye"
         }
      },

      product_shape: {
         1: {
            id: 1,
            product_id: 4,
            shape_id: 2
         }
      },

      color: {
         1: {
            id: 1,
            color: "black"
         },
         2: {
            id: 2,
            color: "tortoise"
         }
      },

      product_color: {
         1: {
            id: 1,
            product_id: 1,
            color_id: 1
         }
      },

      material: {
         1: {
            id: 1,
            material: "acetate"
         },
         2: {
            id: 2,
            material: "metal"
         }
      },

      product_material: {
         1: {
            id: 1,
            product_id: 1,
            material_id: 1
         }
      },

      nose_bridge: {
         1: {
            id: 1,
            nose_bridge: "standard"
         },
         2: {
            id: 2,
            nose_bridge: "low-bridge fit"
         }
      },

      product_nose_bridge: {
         1: {
            id: 1,
            product_id: 10,
            nose_bridge_id: 2
         }
      },

      cart: {
         1: {
            id: 1,
            user_id: 1
         },
         2: {
            id: 2,
            user_id: 2
         }
      },

      cart_products: {
         1: {
            id: 1,
            cart_id: 1,
            product_id: 17,
            quantity: 1,
            frame_width_id: 3,
            prescription_type: "single-vision",
            prescription_method: "email",
            lens_type: "blue-light-filtering",
            lens_material: "polycarbonate",
         },
         2: {
            id: 2,
            cart_id: 2,
            product_id: 8,
            quantity: 2,
            frame_width_id: 1,
            prescription_type: "progressives",
            prescription_method: "call",
            lens_type: "light responsive",
            lens_material: "1.67 high-index"
         },
         // this is the example of a try-on cart product
         3: {
            id: 3,
            cart_id: 2,
            product_id: 3,
            frame_width_id: 1
         }
      },

   ui: {
      loading: false
   },

   session: {
      userId: 1,
      cart_products: [1, 4],
      cart_tryon_products: [1, 3, 4, 3]
   },

   errors: {
      sign_up: ["Email address must be valid.", "Last name is required."],
      sign_in: ["Email address must be valid.", "The information you entered is incorrect. Try again or reset your password."],
      try_on: ["Your try on is now full!"]
   }

}




```