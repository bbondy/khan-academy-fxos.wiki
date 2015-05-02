     {
         options,
         navInfo: {
             topicTreeNode, // Pointer to a child of rootTopicTreeNode
             rootTopicTreeNode: {
                 // ...Entire topic tree...
             },
             navStack: [],
         },
         user: {
            loggedIn: false,
            startedEntities: [],
            completedEntities: [],
         },
         tempStore: {
             video: {
                 showOfflineImage: false,
                 downloadedUrl: "",
                 transcript: [],
             },
             exercise: {
                 hintsUsed: 0,
                 perseusItemData: assessment,
                 level: userExerciseInfo.level,
                 mastered: userExerciseInfo.mastered,
                 practiced: userExerciseInfo.practiced,
                 problemNumber: userExerciseInfo.problemNumber,
                 streak: userExerciseInfo.streak,
                 taskId: userExerciseInfo.taskId,
                 taskAttemptHistory: userExerciseInfo.taskAttemptHistory,
                 longestStreak: userExerciseInfo.longestStreak
             },
             search: "fractions",
         },
     }