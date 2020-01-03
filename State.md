{ 
  entities : {
              users: {
                        1: {
                              id: 1,
                              name: "Ken",
                              email: "ken55@gmail.com",
                              long: 38.555555,   
                              lat: 38.555555,              

                           },
                        2: {
                              id: 2,
                              name: "Jen",
                              email: "jen55@gmail.com"
                              long: 38.555555,       
                              lat: 38.555555,       
                            }
                      },
              cities: {
                        1: {
                              id: 1,
                              name: "San Francisco",
                              lat: -118.245633,
                              long: 38.465632
                           },
                        2: {
                              id: 2,
                              name: "Los Angeles",
                              lat: -118.245633,
                              long: 28.465632
                            }
                      },
              groups: {
                         5: {
                               id: 5,
                               title: "Llama Yoga",
                               description: "Come lay around in the park with llamas and let them walk all over your back its super therapeutic.",
                               city_id: 2,
                               category_id: 5,                                                          
                               image_url: "https://s26.postimg.cc/something/something.jpg",
                            },
                         6: {
                               id: 6,
                               title: "Stalk Hollywood Stars!",
                               description: "Come join us in finding celebrity houses and staking them out.  What do the stars do all day? Let's find out!",
                               city_id: 1,
                               category_id: 10,                                                          
                               image_url: "https://s26.postimg.cc/something/something.jpg",
                            },
                        },
              categories: {
                        10: {
                              id: 6,
                              type: "Exercise"
                           },
                        11: {
                              id: 10,
                              type: "Creepy stuff"
                            }
                      },     
      
              memberships: {
                        10: {
                              id: 10,
                              group_id: 5,
                              user_id: 1,
                              member_type_id: 1
                           },
                        12: {
                              id: 12,
                              group_id: 4,
                              user_id: 2,
                              member_type_id: 2
                           },
                      },                         
              member_type: {
                        1: {
                              id: 1,
                              title: "Founder"
                           },
                        2: {
                              id: 12,
                              title: "Admin"
                           },
                        3: {
                              id: 12,
                              title: "Member"
                           }
                      },

              events: {
                        1: {
                              id: 1,
                              group_id: 2,
                              title: "Let's go camping!",
                              description: "It's so fun to be outside you'll want to sell your house and belongings and move out here with us!"
                              max_attendance: 200,
                              recurring_event_id: 3,
                              start_time: "2000-01-01T17:00:00.000Z",
                              end_time: "2000-01-01T17:00:00.000Z",
                              address: "12 Baker Street, London, England",
                              city_id: 5,
                              category_id: 5,
                              image_url: "https://s26.postimg.cc/something/something.jpg",
                           },
                        2: {
                              id: 12,
                              title: "Admin"
                           },
                        3: {
                              id: 12,
                              title: "Member"
                           },
                      },            
              recurring_event_type: {
                        1: {
                              id: 1,
                              title: "Not recurring"
                           },
                        2: {
                              id: 2,
                              title: "Daily"
                           },
                        3: {
                              id: 3,
                              title: "Weekly"
                           },
                        4: {
                              id: 4,
                              title: "Monthly"
                           },
                        5: {
                              id: 5,
                              title: "Quarterly"
                           }
                        },
              RSVPs: {
                        10: {
                              id: 10,
                              event_id: 5,
                              user_id: 1,
                           },
                        12: {
                              id: 12,
                              event_id: 3,
                              user_id: 2,
                           }
                      },   
            },

  ui: {
          loading: {
                indexLoading: false, 
                detailLoading: false
                   },
          modal: "user"
      },
  errors: {
           events:[],
           group:[],
           session:[]
          },
  session: { 
             current_user: {
                             id: 1,
                             username: "ken",
                             email: "ken55@gmail.com"                  
                           }
            }
}

              