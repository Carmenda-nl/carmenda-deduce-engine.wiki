
# 4. Running the Docker Container




## Prerequisites for Your Data File

Before running the tool, ensure that your dataset meets the following prerequisites:



4. **Data Size**:  
   - Ensure that the dataset is within a manageable size for processing, depending on your machine's resources (e.g., CPU and RAM).

---

## Option 1: Using the Terminal

1. **Pull the Docker Image**

   Open your terminal and run the following command to pull the **Carmenda Pseudonymized Tool** image from Docker Hub:

   ```bash
   docker pull carmenda/pseudonymizer
   ```

2. **Run the Docker Container with Your File**

   Once the image is pulled, you can run the container, specifying your file as the input. Use the following command:

   ```bash
   docker run -v deducerVol:/data -v ${PWD}/path/to/your/file.csv:/data/input/input.csv carmenda/pseudonymizer
   ```

   - Replace `path/to/your/file.csv` with the actual path to your file.
   - The file will be processed, and the pseudonymized output will be stored in the `/data/output` folder inside the container.

3. **Access the Output**

   After the process completes, the pseudonymized file will be available in the `/data/output` folder. You can access this using the mounted volume.

---

## Option 2: Using Docker Desktop

1. **Pull the Docker Image via Terminal**

   Since Docker Desktop doesn't allow searching for images directly, you need to pull the image via Terminal first:

   ```bash
   docker pull carmenda/pseudonymizer
   ```

2. **Run the Container in Docker Desktop**

   - Open **Docker Desktop**.
   - Go to the **Images** tab, where you will see the `carmenda/pseudonymizer` image listed.
   - Click **Run** next to the image.

3. **Set Up Volume for Your Data**

   - When configuring the container in Docker Desktop, set up a **Volume** to bind your local data to the container:
     - Map your local file (e.g., `/path/to/your/file.csv`) to `/data/input/input.csv` inside the container.

4. **Start the Container**

   - After setting up the volume, click **Run** to start the container. The pseudonymization process will begin, and the output will be stored in `/data/output`.

5. **Access the Output**

   Once the container finishes processing, you can retrieve the pseudonymized data from the mounted volume.

---

### Additional Notes

- If you encounter any issues or need help, you can always run the following command to view help options for the tool:

   ```bash
   docker run --entrypoint python carmenda/pseudonymizer pyspark_deducer.py --help
   ```

Make sure that your file meets the requirements, and you're ready to pseudonymize your long-term care data!


![Running Docker Container Screenshot](placeholder_for_screenshot.png)
   
[Previous: Pulling the Docker Image](Pulling‐the‐Docker‐Image) | [Next: Configuring the Pseudonymization](Configuring‐the‐Pseudonymization)