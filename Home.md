## Usage

**1. Create an External Applet:**
   - **Applet Type:** Select URL.
   - **URL:** Specify the website URL. It must be a `Summary Boxes` website. You can use: https://just-bax.github.io/summary-boxes
   - **Trackor Type:** Choose the Trackor Type to which you want to connect your external applet within the portal or etc.
   - **App Icon:** You can set any appropriate icon.
   - **Form Width and Height:** Specify the dimensions as needed.

![image](https://github.com/Just-Bax/summary-boxes/assets/77232794/920e0a69-b49a-420b-8709-0028ed6dcb87)

**2. Add Parameters (Boxes):**
   - **Mandatory Parameter:** Add a parameter named `delimiter`. This parameter is used to determine how to split the result of a query to extract a label and data.
   - **Sample Query:** Ensure that your query result follows this format: `[label][delimiter][data]`. For instance, you can use the following sample query: `SELECT 'User count' || '-' || COUNT(1) FROM users`

![image](https://github.com/Just-Bax/summary-boxes/assets/77232794/998105a4-1381-4499-98f4-52503c15e849)
