
# 4. Running the Docker Container

## Option 1: Using the Terminal


1. **Run the Docker Container with Your File**

   Once the image is pulled, you can run the container, specifying your file as the input. Use the following command:

   ```bash
   docker run -v /Users/yourname/Documents/input_data:/data/input -v /Users/yourname/Documents/output_data:/data/output carmenda/pseudonymizer   


Replace `path/to/your/file.csv` with the actual path to your file.
The file will be processed, and the pseudonymized output will be stored in your specified output folder inside the container.

2. **Access the Output**

   After the process completes, the pseudonymized file will be available in the `/data/output` folder. You can access this using the mounted volume.

---

## Option 2: Using Docker Desktop

1. **Run the Container in Docker Desktop**

   - Go to the **Images** tab, where you will see the `carmenda/pseudonymizer` image listed.
   - Click **Run**  (Play button) next to the image.
   - Click **Optional settings**

3. **Set Up Volume for Your Data**

   - When configuring the container in Docker Desktop, set up a **Volume** to bind your local data to the container:
   - Map your local input folder (e.g., `/path/to/your/folder`) to `/data/input` inside the container.
   - Map your local output folder (e.g., `/path/to/output/folder`) to `/data/output` inside the container.

![How to mount volumes](https://github.com/Carmenda-nl/Carmenda_pseudonymize/blob/main/wiki/images/mount_volumes.png)
4. **Start the Container**

   - After setting up the volume, click **Run** to start the container. The pseudonymization process will begin, and the output will be stored in your specified output folder.

5. **Access the Output**

   Once the container finishes processing, you can retrieve the pseudonymized data from the mounted volume.

---



![Running Docker Container Screenshot](placeholder_for_screenshot.png)
   
[Previous: Pulling the Docker Image](Pulling‐the‐Docker‐Image) | [Next: Configuring the Pseudonymization](Configuring‐the‐Pseudonymization)