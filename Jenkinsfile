pipeline {
    agent any

    parameters {
        string(name: 'FRONTEND_SSH_TARGET', defaultValue: '', description: 'Frontend SSH target, for example ubuntu@10.0.0.10')
        string(name: 'FRONTEND_URL', defaultValue: '', description: 'Frontend public URL')
        string(name: 'APP_BACKEND_PRIVATE_IP', defaultValue: '', description: 'Backend private IP')
    }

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
                        test -n "$FRONTEND_SSH_TARGET"
                        test -n "$APP_BACKEND_PRIVATE_IP"
                        sed "s/BACKEND_HOST/${APP_BACKEND_PRIVATE_IP}/g" nginx.conf > blogflow.conf
                        scp -o StrictHostKeyChecking=no blogflow.conf "$FRONTEND_SSH_TARGET:/tmp/blogflow.conf"
                        ssh -o StrictHostKeyChecking=no "$FRONTEND_SSH_TARGET" \
                          "sudo install -m 0644 /tmp/blogflow.conf /etc/nginx/conf.d/blogflow.conf &&
                           sudo nginx -t && sudo systemctl reload nginx"
                        rm -f blogflow.conf
                    '''
                }
            }
        }

        stage('Smoke test') {
            steps {
                sh 'test -n "$FRONTEND_URL"; curl --fail --show-error --silent "$FRONTEND_URL"'
            }
        }
    }

    post {
        success { echo 'Frontend pipeline succeeded' }
        failure { echo 'Frontend pipeline failed' }
        always { cleanWs() }
    }
}
