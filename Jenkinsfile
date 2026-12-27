pipeline {
    agent any

    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    environment {
        NETLIFY_SITE_ID = '0596afd5-0c14-4080-8d36-f7a2f1de16ce'
        npm_config_cache = "${WORKSPACE}/.npm"
        NETLIFY_AUTH_TOKEN = credentials('netlify-token')
    }

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    node --version
                    npm ci --prefer-offline --no-audit --no-fund
                    npm run build
                '''
            }
        }

        stage('Unit tests') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh 'CI=true npm test'
            }
            post {
                always {
                    junit 'jest-results/junit.xml'
                }
            }
        }

        stage('E2E') {
            agent {
                docker {
                    image 'mcr.microsoft.com/playwright:v1.39.0-jammy'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    mkdir -p /tmp/serve
                    npm install --prefix /tmp/serve --no-audit --no-fund serve@14.2.8
                    /tmp/serve/node_modules/.bin/serve -s build &
                    sleep 10
                    CI=true npx playwright test --reporter=html
                '''
            }
            post {
                always {
                    publishHTML([
                        allowMissing: true,
                        alwaysLinkToLastBuild: false,
                        keepAll: false,
                        reportDir: 'playwright-report',
                        reportFiles: 'index.html',
                        reportName: 'Playwright HTML Report',
                        reportTitles: '',
                        useWrapperFileDirectly: true
                    ])
                }
            }
        }

        stage('Deploy') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    mkdir -p /tmp/netlify
                    npm install --prefix /tmp/netlify --no-audit --no-fund netlify-cli@20.1.1
                    /tmp/netlify/node_modules/.bin/netlify --version
                    echo "Deployment to production. Site ID: $NETLIFY_SITE_ID"
                    /tmp/netlify/node_modules/.bin/netlify status
                '''
            }
        }
    }
}
