```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        name: "project 1",
        body: "description of project 1",
        p_img_url: "image_for_project1.jpg",
        category: "some category",
        creator_id: 100,
        goal_amt: 0,
        deadline: {Mon Jan 28 2019}
      },
      2: {
        id: 1,
        name: "project 2",
        body: "description of project 2",
        p_img_url: "image_for_project2.jpg",
        category: "some category",
        creator_id: 101,
        goal_amt: 1000,
        deadline: {Thu Feb 21 2019}
      },
      3: {
        id: 3,
        name: "project 3",
        body: "description of project 3",
        p_img_url: "image_for_project3.jpg",
        category: "some category",
        creator_id: 102,
        goal_amt: 1000000,
        deadline: {Thu March 21 2019}
      }
    },
    users: {
      1: {
        id: 1,
        name: "sample user 1"
        email: "sampleuseremail@email.com",
        
      }
      2: {
        id: 2,
        name: "sample user 2",
        email: "sampleuseremail2@email.com",
      },
      3: {
        id: 3,
        name: "sample user 3",
        email: "sampleuseremail2@email.com",
      },
    rewards: {
      1: {
        id: 1,
        project_id: 1
        description: "some reward",
        total_donations: 100000
      }
    },
  ui: {

  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectForm: ["Please complete required fields"],
  },
  session: {
    currentUser: {
      id: 2,
      username: "sample user 2",
    }
  }
}
```