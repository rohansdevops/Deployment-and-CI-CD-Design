pipeline {
    agent any

    environment {
        APP_NAME  = 'sync-service'
        DEPLOY_DIR = '/opt/sync-service'
        DEPLOY_USER = 'ubuntu'
        JAR_NAME  = 'sync-service.jar'

        QA_HOST      = credentials('QA_VM_HOST')
        STAGING_HOST = credentials('STAGING_VM_HOST')
        PROD_HOST    = credentials('PROD_VM_HOST')

        MONGO_URI_QA      = credentials('MONGO_URI_QA')
        MONGO_URI_STAGING = credentials('MONGO_URI_STAGING')
        MONGO_URI_PROD    = credentials('MONGO_URI_PROD')
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Build & Test') {
            steps {
                sh 'chmod +x mvnw && ./mvnw clean package --batch-mode --no-transfer-progress'
            }
            post {
                always { junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml' }
                success { archiveArtifacts artifacts: 'target/*.jar' }
            }
        }

        stage('Deploy → QA') {
            when { branch 'develop' }
            steps { script { deploy(env.QA_HOST, 'qa', env.MONGO_URI_QA) } }
        }

        stage('Approve → Staging') {
            when { branch 'release' }
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: 'Deploy to Staging?', ok: 'Approve', submitter: 'team-lead,devops'
                }
            }
        }

        stage('Deploy → Staging') {
            when { branch 'release' }
            steps { script { deploy(env.STAGING_HOST, 'staging', env.MONGO_URI_STAGING) } }
        }

        stage('Approve → Production') {
            when { branch 'main' }
            steps {
                timeout(time: 60, unit: 'MINUTES') {
                    input message: 'Deploy to PRODUCTION? (Approval 1/2)', ok: 'Approve', submitter: 'tech-lead,cto'
                }
                timeout(time: 60, unit: 'MINUTES') {
                    input message: 'Deploy to PRODUCTION? (Approval 2/2)', ok: 'Approve', submitter: 'devops-lead,cto'
                }
            }
        }

        stage('Deploy → Production') {
            when { branch 'main' }
            steps { script { deploy(env.PROD_HOST, 'prod', env.MONGO_URI_PROD) } }
        }
    }

    post {
        always { cleanWs() }
    }
}

// ── Deploy function ──────────────────────────────────────────────────────────
def deploy(String host, String profile, String mongoUri) {
    def jar = sh(script: 'ls target/*.jar | head -1', returnStdout: true).trim()

    sshagent(['GCP_SSH_KEY']) {

        // Backup → Stop → Upload → Start
        sh """
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${host} '
                mkdir -p ${DEPLOY_DIR}
                [ -f ${DEPLOY_DIR}/${JAR_NAME} ] && cp ${DEPLOY_DIR}/${JAR_NAME} ${DEPLOY_DIR}/${JAR_NAME}.bak
                pkill -f ${JAR_NAME} || true
                sleep 3
            '
            scp -o StrictHostKeyChecking=no ${jar} ${DEPLOY_USER}@${host}:${DEPLOY_DIR}/${JAR_NAME}
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${host} '
                nohup java -Xms256m -Xmx512m \
                    -Dspring.profiles.active=${profile} \
                    -Dspring.data.mongodb.uri="${mongoUri}" \
                    -jar ${DEPLOY_DIR}/${JAR_NAME} \
                    > ${DEPLOY_DIR}/app.log 2>&1 &
                echo "Started PID \$!"
            '
        """

        // Health check → auto rollback on failure
        sh """
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${host} '
                for i in \$(seq 1 12); do
                    STATUS=\$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/actuator/health || true)
                    [ "\$STATUS" = "200" ] && echo "Health OK" && exit 0
                    echo "Attempt \$i/12 – status \$STATUS, retrying..."
                    sleep 10
                done

                echo "Health check failed – rolling back"
                pkill -f ${JAR_NAME} || true
                sleep 2
                cp ${DEPLOY_DIR}/${JAR_NAME}.bak ${DEPLOY_DIR}/${JAR_NAME}
                nohup java -Xms256m -Xmx512m \
                    -Dspring.profiles.active=${profile} \
                    -Dspring.data.mongodb.uri="${mongoUri}" \
                    -jar ${DEPLOY_DIR}/${JAR_NAME} \
                    > ${DEPLOY_DIR}/app.log 2>&1 &
                exit 1
            '
        """
    }
}