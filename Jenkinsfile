pipeline{
 tools{
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
     agent {
		 label 'jenkins_slave'
	 }
	  
	  stages{
	  
	  stage("checkout"){
	   steps{
	   git 'https://github.com/nafishaparween/webapp_jenkins_tomcat_deployment.git'
	   }
	                  }
	
	   stage("compile"){
	    steps{
		 sh 'mvn compile'
		}
		}
       stage("test"){
	    steps{
		 sh 'mvn test'
		}
		}
       stage("package"){
	    steps{
		 sh 'mvn clean package'
                 sh "mv target/*.war target/myweb_assign.war"

		}
		}
   stage("deploy"){
	   steps{

     sshagent(credentials: ['tomcat-password'], executable: '') {

	        sh """
                 
            scp -o StrictHostKeyChecking=no target/myweb.war ec2-user@13.126.115.109:/home/ec2-user/tomcat10/webapps/

              ssh ec2-user@13.126.115.109 /home/ec2-user/tomcat10/bin/shutdown.sh
               ssh ec2-user@13.126.115.109 /home/ec2-user/tomcat10/bin/startup.sh
            
          
          """

}

	   
		}
		  
	  }
// stage(backup)
// 		  {
//   steps{

// 	  nexusArtifactUploader artifacts: [[artifactId: 'idream-it-solutions', classifier: '', file: 'target/myweb.war', type: '.war']], credentialsId: 'nexus', groupId: 'com.idream.webapp', nexusUrl: '13.204.79.196:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'repoR', version: '1.1'
//   }
	
// }

	}
	}
