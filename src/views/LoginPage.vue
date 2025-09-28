<template>
    <v-container>


       <v-row  justify="center" >
            <v-col cols="12" sm="4" md="6" >
                <v-card>
                    <v-card-title class ="text-h5 text-center">로그인</v-card-title>
                
                <v-card-text>
                    <v-form @submit.prevent="doLogin">
                          
                        <v-text-field
                            label="email"
                            v-model="email"
                            required
                            type="email"
                        >
                        </v-text-field>    

                    
        
                        <v-text-field
                            label="password"
                            v-model="password"
                            required
                            type="password"
                        >
                        </v-text-field>

                        <v-btn type="submit" color="primary" block>로그인  </v-btn>

                    </v-form>

                </v-card-text>
            </v-card>

            </v-col>

       </v-row> 
    </v-container>


</template>

<script> 
import axios from "@/utils/axios";
import { jwtDecode } from "jwt-decode";
export default{

    data(){
        return {
    
        email:"",
        password:""
        }

    },
    methods:{

      async doLogin(){
            try {
                const loginData = {email:this.email, password:this.password};
                const response = await axios.post('/member/doLogin', loginData);
                console.log(response);

                const token = response.data.token;
                
                console.log(jwtDecode(token));

                const role = jwtDecode(token).role;
                const email = jwtDecode(token).sub;

                localStorage.setItem("role", role);
                localStorage.setItem("email", email);
                localStorage.setItem("token", token);
                
                window.location.href = '/';
            } catch (error) {
                console.error('로그인 에러:', error);
                if (error.response) {
                    alert(`로그인 실패: ${error.response.data.message || '서버 오류가 발생했습니다.'}`);
                } else if (error.request) {
                    alert('서버에 연결할 수 없습니다. 네트워크 연결을 확인해주세요.');
                } else {
                    alert('로그인 중 오류가 발생했습니다.');
                }
            }
      }
    }


}




</script>