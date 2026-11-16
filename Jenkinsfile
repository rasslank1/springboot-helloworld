pipeline {
    agent any

    environment {
        NEXUS_URL   = 'http://192.168.64.3:8081'
        GROUP_ID    = 'com.example'
        ARTIFACT_ID = 'demo'
        VERSION     = '0.0.1-SNAPSHOT'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_USERNAME/YOUR_REPO.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Push to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                                                  usernameVariable: 'NEXUS_USER',
                                                  passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
cat > settings.xml <<EOF
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
EOF

mvn -s settings.xml deploy:deploy-file \
  -Dfile=target/${ARTIFACT_ID}-${VERSION}.jar \
  -DgroupId=${GROUP_ID} \
  -DartifactId=${ARTIFACT_ID} \
  -Dversion=${VERSION} \
  -Dpackaging=jar \
  -DrepositoryId=nexus \
  -Durl=${NEXUS_URL}/repository/maven-snapshots/

rm -f settings.xml
'''
                }
            }
        }
    }
}

