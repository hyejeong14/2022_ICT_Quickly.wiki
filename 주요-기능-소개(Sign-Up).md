# ⌛ Sign Up

## ✔ 회원가입
* 회원가입 시 받은 입력 정보를 php파일로 전달해 dothome에서 관리
* 응급 상황 시 보호자에게 SMS 전송을 위해 연락처 기입

## 💻 Code
<details>
<summary>RegisterActivity.java</summary>

```
package com.example.sample12;

import androidx.appcompat.app.AppCompatActivity;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.CheckBox;
import android.widget.EditText;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.Toast;

import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.toolbox.Volley;

import org.json.JSONException;
import org.json.JSONObject;

public class RegisterActivity extends AppCompatActivity {

    private EditText et_id, et_pass, et_name, et_age, et_phone_number;
    private Button btn_register;


    public RegisterActivity() {
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_register);

        et_id = findViewById(R.id.et_id);
        et_pass = findViewById(R.id.et_pass);
        et_name = findViewById(R.id.et_name);
        et_age = findViewById(R.id.et_age);
        //보호자 전화번호
        et_phone_number = findViewById(R.id.et_phone_number);


        //회원가입 클릭시
        btn_register = findViewById(R.id.btn_register);
        btn_register.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                //EditText에 현재 입력되있는 값을 가져온다.
                String userID = et_id.getText().toString();
                String userPass = et_pass.getText().toString();
                String userName = et_name.getText().toString();
                int userAge = Integer.parseInt(et_age.getText().toString());
                //보호자 전화번호
                int Phone_number = Integer.parseInt(et_phone_number.getText().toString());

                Response.Listener<String> responseListener = new Response.Listener<String>() {
                    @Override
                    public void onResponse(String response) {
                        try {
                            JSONObject jsonObject = new JSONObject(response);
                            boolean success = jsonObject.getBoolean("success");
                            if (success) {//회원등록이 성공한 경우
                                Toast.makeText(getApplicationContext(), "회원 등록에 성공하였습니다.", Toast.LENGTH_SHORT).show();
                                Intent intent = new Intent(RegisterActivity.this, Login.class);
                                startActivity(intent);
                            } else {//회원등록 실패
                                Toast.makeText(getApplicationContext(), "회원 등록에 실패하였습니다.", Toast.LENGTH_SHORT).show();
                                return;
                            }
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }

                    }
                };
                RegisterRequest registerRequest = new RegisterRequest(userID, userPass, userName, userAge, Phone_number, responseListener);
                RequestQueue queue = Volley.newRequestQueue(RegisterActivity.this);
                queue.add(registerRequest);
            }
        });

    }
}
```
</details>
<details>
<summary>RegisterRequest.java</summary>

```
package com.example.sample12;

import com.android.volley.AuthFailureError;
import com.android.volley.Response;
import com.android.volley.toolbox.StringRequest;

import java.lang.reflect.Method;
import java.util.HashMap;
import java.util.Map;
public class RegisterRequest extends StringRequest {

    final static private String URL = "http://j4895.dothome.co.kr/Register.php";
    private Map<String, String> map;

    public RegisterRequest(String userID, String userPassword, String userName,
                           int userAge, int Phone_number,Response.Listener<String> Listener) {
        super(Method.POST,URL,Listener,null);

        map = new HashMap<>();
        map.put("userID",userID);
        map.put("userPassword",userPassword);
        map.put("userName",userName);
        map.put("userAge",userAge + "");
        //보호자
        map.put("Phone_number",Phone_number+"");

    }

    @Override
    protected Map<String, String> getParams() throws AuthFailureError {
        return map;
    }

}
```
</details>

## 📷 View
<details>
<summary>Image</summary>

<p>
<img src = "https://user-images.githubusercontent.com/93397687/194198388-d75b968c-00ec-4194-b232-238d55972967.jpg" height = "680px" width = "300px")
</p>