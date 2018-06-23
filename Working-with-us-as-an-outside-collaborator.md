### Working with us as an outside collaborator
1. Fork the repository to your local Github account. All branches will be copied too.
Now your **origin** points to YOUR fork of the project.

 
2. We work in the dev2 branch. Switch to it.
```
git fetch origin
git checkout dev2
```
3. Build
```
npm install
```

4. Run all tests. Test should pass.
```
npm run test
```

5. Now check the task tracker. You should move the task to 'In progress'.
DO NOT WORK without open task! Even if this is a minor change -> better to open new task. For example:
![Tasks picture](https://i.imgsafe.org/0f/0fc9fe0286.png)

6. Now write the code. Don't forget to write or update tests. 
7. Run all tests before committing. They should pass.
```
npm run test
```

8. Now commit your changes:
```
git commit -a -m "I fixed the bug #23 - wrong number of arguments in the Voting constructor"
```

9. Ok. Now push your commits to YOUR fork on the github.
```
# Pushing to dev2 branch
git push origin dev2
```

10. Once code is pushed to YOUR repository -> create new Pull Request TO our main repository.
![Pull Request](https://image.ibb.co/cK0YVJ/pull_request.png)

11. You SHOULD request the code review. We do not allow to merge the Pull Request without it going through the code review. During the code review we can ask you for some changes or will write you some comments.
12. Move task to 'In review' column
13. Once code review  is complete -> we will merge your Pull Request to the **dev2** branch