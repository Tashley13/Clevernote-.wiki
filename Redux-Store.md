```js
{

    notebooks: {
        byid: {
            1:{
                id: 1,
                name: 'Notebook 1',
                user_id: 1,
                created_at: '07-24-2024 11:11:1111',
                updated_at: '07-24-2024 11:11:1111'
            },
            2:{
                id: 2,
                name: 'Notebook 2',
                user_id: 2,
                created_at: '07-24-2024 11:11:1111',
                updated_at: '07-24-2024 11:11:1111'
            },
            3:{
                id: 3,
                name: 'Notebook 3',
                user_id: 3,
                created_at: '07-24-2024 11:11:1111',
                updated_at: '07-24-2024 11:11:1111'
            },
            4:{
                id: 4,
                name: 'Notebook 4',
                user_id: 4,
                created_at: '07-24-2024 11:11:1111',
                updated_at: '07-24-2024 11:11:1111'
            }
        },
        addIds: [1, 2, 3, 4]
    },

    notes: {
        byId : {
              1 : {
                id: 1
                title: 'Note 1'
                content: 'Note content 1'
                user_id: 1
                notebook_id: 1
                created_at: '07-24-2024 11:11:1111'
                updated_at: '07-25-2024 03:11:1111'
                   },                
               2 : {
                id: 2
                title: 'Note 2'
                content: 'Note content 2'
                user_id: 2
                notebook_id: 2
                created_at: '07-24-2024 00:11:1111'
                updated_at: '07-25-2024 05:11:1111'
                   },
               3 : {
                id: 3
                title: 'Note 3'
                content: 'Note content 3'
                user_id: 1
                notebook_id: 1
                created_at: '07-24-2024 01:11:1111'
                updated_at: '07-25-2024 07:11:1111'
                   },
               4 : {
                id: 4
                title: 'Note 4'
                content: 'Note content 4'
                user_id: 2
                notebook_id: 3
                created_at: '07-24-2024 02:11:1111'
                updated_at: '07-25-2024 13:11:1111'
                   },
               5 : {
                id: 5
                title: 'Note 5'
                content: 'Note content 5'
                user_id: 3
                notebook_id: 4
                created_at: '07-24-2024 04:11:1111'
                updated_at: '07-25-2024 15:11:1111'
                   }
                },
        allIds: [1, 2, 3, 4, 5]
            },

    tasks: {
        byId: {
            1: {
                id: 1,
                title: 'Task 1',
                body: 'Task body 1',
                status: true,
                due_date: '2024-08-01',
                priority: 1,
                user_id: 1,
                created_at: '2024-07-24 11:11:11',
                updated_at: '2024-07-24 11:11:11'
            },
            2: {
                id: 2,
                title: 'Task 2',
                body: 'Task body 2',
                status: false,
                due_date: '2024-08-02',
                priority: 2,
                user_id: 2,
                created_at: '2024-07-24 11:11:11',
                updated_at: '2024-07-24 11:11:11'
            },
            3: {
                id: 3,
                title: 'Task 3',
                body: 'Task body 3',
                status: true,
                due_date: '2024-08-03',
                priority: 3,
                user_id: 1,
                created_at: '2024-07-24 11:11:11',
                updated_at: '2024-07-24 11:11:11'
            },
            4: {
                id: 4,
                title: 'Task 4',
                body: 'Task body 4',
                status: false,
                due_date: '2024-08-04',
                priority: 1,
                user_id: 2,
                created_at: '2024-07-24 11:11:11',
                updated_at: '2024-07-24 11:11:11'
            }
        },
        allIds: [1, 2, 3, 4]
    },

    tags: {
	byId: {
		1: {
			id: 1,
			tagName: "Test tag 1",
			user_id: 1,
			createdAt: '07-24-2024 11:11:1111',
			updatedAt: '07-24-2024 11:11:1111'
		},
		2: {
			id: 2,
			tagName: "Test tag 2",
			user_id: 2,
			createdAt: '07-24-2024 11:11:1111',
			updatedAt: '07-24-2024 11:11:1111'
		},
		3: {
			id: 3,
			tagName: "Test tag 3",
			user_id: 3,
			createdAt: '07-24-2024 11:11:1111',
			updatedAt: '07-24-2024 11:11:1111'
		},
		4: {
			id: 4,
			tagName: "Test tag 4",
			user_id: 4,
			createdAt: '07-24-2024 11:11:1111',
			updatedAt: '07-24-2024 11:11:1111'
		}
	},
	allIds: [1, 2, 3, 4]
}

}
```