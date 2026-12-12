// FridgeChef CI/CD pipeline (Assignment 3, CSC418 DevOps for Cloud Computing)
//
// Triggered by a GitHub push webhook. It:
//   1. checks out the application code and reads who made the push from the commit,
//   2. builds and (re)deploys the app + MySQL with Docker Compose,
//   3. fetches the Selenium test code from its own GitHub repository,
//   4. runs the tests in a Docker container with headless Chrome,
//   5. emails the results to the person who made the push.

pipeline {
    agent any

    triggers {
        githubPush()   // run whenever GitHub sends a push event to /github-webhook/
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        TEST_REPO   = 'https://github.com/Tehreem-Javed781/fridgechef-selenium-tests.git'
        TEST_BRANCH = 'main'
        PROJECT     = 'fridgechef'                 // docker compose project name
        APP_URL     = 'http://localhost'           // how the test container reaches the app on this EC2 host
        TEST_IMAGE  = 'fridgechef-selenium-tests'
    }

    stages {

        stage('Checkout application code') {
            steps {
                checkout scm
                script {
                    // The recipient comes from the commit itself, never hard-coded.
                    env.COMMIT_EMAIL   = sh(script: 'git log -1 --pretty=format:%ae', returnStdout: true).trim()
                    env.COMMIT_AUTHOR  = sh(script: 'git log -1 --pretty=format:%an', returnStdout: true).trim()
                    env.COMMIT_SUBJECT = sh(script: 'git log -1 --pretty=format:%s',  returnStdout: true).trim()
                    env.COMMIT_SHORT   = sh(script: 'git rev-parse --short HEAD',     returnStdout: true).trim()

                    // Public address of this EC2 instance, for the link in the email.
                    def ip = sh(returnStdout: true, script: '''
                        TOKEN=$(curl -s -m 3 -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60" || true)
                        curl -s -m 3 -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4 || true
                    ''').trim()
                    env.PUBLIC_APP_URL = ip ? "http://${ip}" : 'http://<EC2-public-IP>'
                }
                echo "Commit ${env.COMMIT_SHORT} pushed by ${env.COMMIT_AUTHOR} <${env.COMMIT_EMAIL}>: ${env.COMMIT_SUBJECT}"
            }
        }

        stage('Build & deploy (Docker Compose)') {
            steps {
                sh 'docker compose -p $PROJECT up -d --build'
                sh '''
                    echo "Waiting for FridgeChef to answer on $APP_URL/health ..."
                    for i in $(seq 1 40); do
                        if curl -fs "$APP_URL/health"; then
                            echo ""
                            echo "FridgeChef is up and connected to MySQL."
                            exit 0
                        fi
                        sleep 3
                    done
                    echo "FridgeChef did not become healthy in time."
                    docker compose -p $PROJECT ps
                    docker compose -p $PROJECT logs --tail=80
                    exit 1
                '''
                sh 'docker compose -p $PROJECT ps'
            }
        }

        stage('Fetch Selenium tests from GitHub') {
            steps {
                dir('selenium-tests') {
                    git branch: "${TEST_BRANCH}", url: "${TEST_REPO}"
                }
            }
        }

        stage('Test (headless Chrome in Docker)') {
            steps {
                dir('selenium-tests') {
                    sh 'docker build -t $TEST_IMAGE .'
                    script {
                        def rc = sh(returnStatus: true, script: '''
                            rm -rf reports && mkdir -p reports
                            docker run --rm --network host --shm-size=2g \
                                -u "$(id -u):$(id -g)" -e HOME=/tmp \
                                -e BASE_URL="$APP_URL" \
                                -v "$PWD/reports:/tests/reports" \
                                $TEST_IMAGE
                        ''')
                        if (rc == 1) {
                            unstable('Some Selenium tests failed. See the test report.')
                        } else if (rc != 0) {
                            error("The test run did not complete (pytest exit code ${rc}).")
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                def summary = 'No test results were produced (the build stopped before or during the test stage).'
                if (fileExists('selenium-tests/reports/junit.xml')) {
                    def r = junit testResults: 'selenium-tests/reports/junit.xml', allowEmptyResults: true
                    summary = "${r.passCount} passed, ${r.failCount} failed, ${r.skipCount} skipped (${r.totalCount} total)"
                }
                archiveArtifacts artifacts: 'selenium-tests/reports/**', allowEmptyArchive: true

                def table = fileExists('selenium-tests/reports/summary.html') ?
                        readFile('selenium-tests/reports/summary.html') : ''
                def subject = (env.COMMIT_SUBJECT ?: '').replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')

                if (!env.COMMIT_EMAIL) {
                    echo 'No commit email found, so no email was sent.'
                    return
                }
                emailext(
                    to: env.COMMIT_EMAIL,
                    subject: "FridgeChef build #${env.BUILD_NUMBER} ${currentBuild.currentResult}: ${summary}",
                    mimeType: 'text/html',
                    attachmentsPattern: 'selenium-tests/reports/report.html',
                    attachLog: true,
                    body: """
<div style="font-family:Arial,Helvetica,sans-serif;font-size:14px;color:#222">
  <h2 style="margin:0 0 8px">FridgeChef pipeline: ${currentBuild.currentResult}</h2>
  <p>Hi ${env.COMMIT_AUTHOR}, your push triggered Jenkins build #${env.BUILD_NUMBER}. Here are the Selenium test results.</p>
  <table cellpadding="6" style="border-collapse:collapse">
    <tr><td><b>Commit</b></td><td>${env.COMMIT_SHORT}: ${subject}</td></tr>
    <tr><td><b>Pushed by</b></td><td>${env.COMMIT_AUTHOR} &lt;${env.COMMIT_EMAIL}&gt;</td></tr>
    <tr><td><b>Tests</b></td><td><b>${summary}</b></td></tr>
    <tr><td><b>Deployed app</b></td><td><a href="${env.PUBLIC_APP_URL}">${env.PUBLIC_APP_URL}</a></td></tr>
    <tr><td><b>Jenkins build</b></td><td><a href="${env.BUILD_URL}">${env.BUILD_URL}</a></td></tr>
  </table>
  ${table}
  <p style="color:#666">The full HTML test report (report.html) and the build log are attached.</p>
</div>
"""
                )
            }
        }
    }
}
