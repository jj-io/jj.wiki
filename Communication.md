### Login

- Procedure

    ```
             Email + Password with salt + HTTPS  
    Client -------------------------------------> Server  
           <-------------------------------------  
                       Secret + HTTPS  
    ```

- Success

    ```
    HTTP 200
    /r/n
    [secret]
    ```

- Failed

    ```
    HTTP 401
    /r/n
    [reason]
    ```

- Maintain

    ```
    HTTP 302
    Location:[url to be opened]
    /r/n
    ```

