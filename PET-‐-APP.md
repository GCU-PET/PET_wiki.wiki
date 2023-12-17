https://github.com/GCU-PET/PET_APP_DEV.git   

***

Our app is composed of three tabs.
<br>
1. Camera Tab
2. Home Tab
3. User Tab

## Login Screen 
<br>
When you first access the app, a login screen will appear. If you don't have an account, you can proceed to the sign-up page.
<br><br>
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/b6eb87d2-3f39-47d8-9384-2bab02f30ec8" width="25%">
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/8cbc7393-5a19-4474-a1f3-513965f977be" width="25%">
<br>

## Camera Tab
<br>
The Camera tab is connected to the home camera, allowing users to view the live feed from the home camera in real-time.

## Home Tab
<br>
The Home tab is where users can view statistical information on their pet's behavior.
<br><br>
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/9ca81a5b-c6b9-48d8-a9b4-83b3510ccf3a" width="25%">
<br>

## User Tab
<br>
You can modify user information and check the board in the User tab.
<br> <br>
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/01d56897-1b84-4123-b386-d31a1823ca77" width="25%">
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/42d621ef-1098-42f1-a1d2-b05b1fcf03f5" width="25%">
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/54fb290b-e470-4c99-a598-bea7b04ef672" width="25%">
<br>

## Server Connection
<br>
Use the SendDataTask.java class to exchange data with the server.

    public class SendDataTask extends AsyncTask<String, Void, String> {
        private final OnTaskCompleted listener;

        public SendDataTask(OnTaskCompleted listener) {
            this.listener = listener;
        }


        @Override
        protected String doInBackground(String... strings) {
            // Create a JSON array and store the contents of 'strings' in the appropriate format.
            // Send data to the server
            //  receive response data.
            // Close the connection
        }

        // Method executed after contacting the server.
        @Override
        protected void onPostExecute(String result) {
            if (result != null) {
                // Perform the task utilizing the "result".
                Log.e("Result", "Result received: " + result);

                if ("success".equals(result)) {
                    Log.e("test", "true");
                } else {
                    Log.e("test", "false");
                }

                if (listener != null) {
                    listener.onTaskCompleted(result);
                }
            }
        }
    }
<br>
