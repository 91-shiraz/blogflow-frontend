pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Validate configuration') {
            steps {
                sh '''
                    test -s nginx.conf
                    grep -q 'BACKEND_HOST' nginx.conf
                '''
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['frontend-ssh-credential']) {
                    sh '''
                        scp nginx.conf "$FRONTEND_HOST:/tmp/blogflow.conf"
                        ssh -o StrictHostKeyChecking=no "$FRONTEND_HOST" \
                          "sudo sed 's/BACKEND_HOST/'\"$APP_BACKEND_PRIVATE_IP\"'/g' /tmp/blogflow.conf | sudo tee /etc/nginx/conf.d/blogflow.conf >/dev/null &&
                           sudo nginx -t && sudo systemctl reload nginx"
                    '''
                }
            }
        }

        stage('Smoke test') {
            steps {
                sh 'curl --fail --show-error --silent "$FRONTEND_URL"'
            }
        }
    }

    post {
        success { echo 'Frontend pipeline succeeded' }
        failure { echo 'Frontend pipeline failed' }
        always { cleanWs() }
    }
}
