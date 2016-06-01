### Setup

In order to use Google APIs, you have to add your own **Server API key**.

1. Go to the [Google Developer Console](https://console.developers.google.com/project/_/apiui/apis/library)

2. From the project drop-down, select an existing project, or create a new one by selecting **Create a new project**.

3. In the sidebar under "API Manager", select **Credentials**, then select the **OAuth consent screen** tab.
  - Choose an **Email Address**, specify a **Product Name** (e.g. "GeoWahl"), and press **Save**.

4. In the **Credentials** tab, select the **New credentials** drop-down list, and choose **API key**.

5. In the **Create a new key dialog box** select **Server key**.

6. Specify a **Name** for the Server key (e.g. "GeoWahl Server"). 
  - Optionally you can limit requests to a list of **IP addresses**.

7. Finally press the **Create** button.

**NOTE** It may take up to 5 minutes for settings to take effect.

### Activate APIs

The following Google APIs have to be activated:
  - Google Maps Geocoding API
  - Google Places API Web Service 

In the sidebar under "API Manager", select **Google APIs**, the search and select the afore mentioned APIs and press the **Enable** button.

### Usage

1. In the sidebar under "API Manager", select **Credentials**, then copy your key from the **API keys** section.

2. Change the environment variable `API_KEY` in your `.env` file to your selected API key.