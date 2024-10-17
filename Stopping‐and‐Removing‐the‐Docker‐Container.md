
## 8. Stopping and Removing the Docker Container

After you’ve finished running the **Carmenda Pseudonymized Tool**, it’s important to stop and remove the Docker container to free up resources.

### Stopping and Removing the Container via Terminal:
To stop and remove the Docker container using the terminal, run the following commands:

```bash
docker stop pseudonymize-container
docker rm pseudonymize-container
```

- **docker stop pseudonymize-container**: This command stops the running container.
- **docker rm pseudonymize-container**: This removes the stopped container from your system.

Make sure to replace `pseudonymize-container` with the actual name or container ID if it’s different.

### Stopping and Removing the Container via Docker Desktop:
If you are using Docker Desktop, you can stop and remove the container through the user interface:

1. Open **Docker Desktop**.
2. Navigate to the **Containers/Apps** tab.
3. Find the container that is running the pseudonymization tool (e.g., `pseudonymize-container`).
4. Click the **Stop** button to stop the container.
5. After stopping, click the **Remove** (trash bin) icon to delete the container.

By stopping and removing the container, you ensure that no unnecessary resources are used, and the environment is kept clean.



[Previous: Verifying the Output](Verifying‐the‐Output) | [Next: Uploading the data](Uploading-the-data)