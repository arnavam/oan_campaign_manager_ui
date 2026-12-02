// =============================================================================
//  Jenkinsfile: OAN Campaigns UI (the Campaign Manager portal, Next.js).
//
//  develop  -> build the image once, push to ECR, package the Helm chart pinned
//              by digest, deploy to dev, verify, and publish to oan-helm.
//  staging  -> promote develop's image digest & chart (no rebuild), deploy to
//              staging (QA), verify, and publish to oan-helm.
//  other    -> checkout + install & validate only (PRs also checked by GHA).
//
//  Tag: <package.json version>-<branch>.<build>, e.g. 0.1.0-develop.7.
//  Agent needs: docker, aws cli v2, python3, git. Deploy agent (oan-ci-deploy): helm, kubectl.
//  Credentials: AWS_ACCOUNT_ID (string), oan-dev-kubeconfig, oan-qa-kubeconfig (files),
//               oan-helm-fork-token (usernamePassword).
// =============================================================================
pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '30'))
    timeout(time: 45, unit: 'MINUTES')
  }

  environment {
    AWS_REGION          = 'ap-south-1'
    ECR_REPO            = 'eoan/oan-campaigns/campaigns-ui'
    CAMPAIGNS_NAMESPACE = 'campaigns'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script {
          def sha = sh(returnStdout: true, script: 'git rev-parse --short=7 HEAD').trim()
          env.DEPLOY_ENV = env.BRANCH_NAME == 'staging' ? 'staging' : 'dev'
          env.IMAGE_TAG_BUILD = "${env.DEPLOY_ENV}-${env.BUILD_NUMBER}-${sha}"
          echo "Branch ${env.BRANCH_NAME} -> env=${env.DEPLOY_ENV} build_tag=${env.IMAGE_TAG_BUILD}"
        }
      }
    }

    stage('Install & validate') {
      steps {
        sh '''
          docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp \
            -v "$PWD":/app -w /app node:24-alpine \
            sh -c "npm ci --no-audit --no-fund && sh ci/validate.sh"
        '''
      }
    }

    stage('Build image') {
      when { branch 'develop' }
      steps {
        sh '''
          docker build --pull \
            --label org.opencontainers.image.revision="$(git rev-parse HEAD)" \
            -t "oan-campaigns-ui:${IMAGE_TAG_BUILD}" \
            .
        '''
      }
    }

    stage('Push image') {
      when { branch 'develop' }
      steps {
        withCredentials([string(credentialsId: 'AWS_ACCOUNT_ID', variable: 'AWS_ACCOUNT_ID')]) {
          script {
            env.IMMUTABLE_TAG = sh(returnStdout: true, script: 'python3 ci/package_chart.py version').trim()
          }
          sh '''#!/usr/bin/env bash
            set -euo pipefail
            REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
            IMAGE_URI="${REGISTRY}/${ECR_REPO}"

            aws ecr get-login-password --region "${AWS_REGION}" \
              | docker login --username AWS --password-stdin "${REGISTRY}"

            aws ecr describe-repositories --region "${AWS_REGION}" --repository-names "${ECR_REPO}" >/dev/null 2>&1 \
              || aws ecr create-repository --region "${AWS_REGION}" --repository-name "${ECR_REPO}" >/dev/null

            docker tag "oan-campaigns-ui:${IMAGE_TAG_BUILD}" "${IMAGE_URI}:${IMMUTABLE_TAG}"
            docker push "${IMAGE_URI}:${IMMUTABLE_TAG}"
            docker rmi "oan-campaigns-ui:${IMAGE_TAG_BUILD}" "${IMAGE_URI}:${IMMUTABLE_TAG}" || true
            echo "Pushed ${IMAGE_URI}:${IMMUTABLE_TAG}"
          '''
        }
      }
    }

    stage('Package chart') {
      when { anyOf { branch 'develop'; branch 'staging' } }
      steps {
        withCredentials([string(credentialsId: 'AWS_ACCOUNT_ID', variable: 'AWS_ACCOUNT_ID')]) {
          script {
            env.IMMUTABLE_TAG    = sh(returnStdout: true, script: 'python3 ci/package_chart.py version').trim()
            env.IMAGE_TAG        = env.IMMUTABLE_TAG
            env.SOURCE_COMMIT    = sh(returnStdout: true, script: 'git rev-parse --verify HEAD').trim()
            env.COMMIT_SUBJECT   = sh(returnStdout: true, script: 'git log -1 --pretty=%s').trim()
            env.IMAGE_REPOSITORY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}"

            if (env.BRANCH_NAME == 'develop') {
              env.IMAGE_DIGEST = sh(
                returnStdout: true,
                script: 'aws ecr describe-images --region "$AWS_REGION" --repository-name "$ECR_REPO" --image-ids imageTag="$IMMUTABLE_TAG" --query "imageDetails[0].imageDigest" --output text'
              ).trim()
            }
            if (env.BRANCH_NAME == 'staging') {
              withCredentials([gitUsernamePassword(credentialsId: scm.userRemoteConfigs[0].credentialsId, gitToolName: 'Default')]) {
                sh 'git fetch --quiet --no-tags origin +refs/heads/develop:refs/remotes/origin/develop'
              }
            }
          }
          sh "python3 ci/package_chart.py ${env.BRANCH_NAME == 'staging' ? 'promote' : 'package'}"
        }
        stash name: 'built-chart', includes: 'built-chart/**'
      }
    }

    stage('Deploy') {
      when { beforeAgent true; anyOf { branch 'develop'; branch 'staging' } }
      agent { label 'oan-ci-deploy' }
      options { timeout(time: 20, unit: 'MINUTES') }
      steps {
        checkout scm
        sh 'rm -rf built-chart'
        unstash 'built-chart'
        withCredentials([
          string(credentialsId: 'AWS_ACCOUNT_ID', variable: 'AWS_ACCOUNT_ID'),
          file(credentialsId: env.BRANCH_NAME == 'staging' ? 'oan-qa-kubeconfig' : 'oan-dev-kubeconfig', variable: 'KUBECONFIG')
        ]) {
          sh '''#!/usr/bin/env bash
            set -euo pipefail
            export IMAGE_REPOSITORY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}"
            bash ci/deploy-helm.sh
          '''
        }
      }
    }

    stage('Verify') {
      when { beforeAgent true; anyOf { branch 'develop'; branch 'staging' } }
      agent { label 'oan-ci-deploy' }
      steps {
        sh '''#!/usr/bin/env bash
          set -euo pipefail
          base_domain=$(grep -E '^[[:space:]]*baseDomain:' "helm/environments/${DEPLOY_ENV}/oan-campaigns-ui.yaml" | awk '{print $2}' | tr -d '"'\''' || true)
          url=$(grep -E '^[[:space:]]*PUBLIC_URL:' "helm/environments/${DEPLOY_ENV}/oan-campaigns-ui.yaml" | awk '{print $2}' | tr -d '"'\''' || true)
          if [[ -z "${url}" && -n "${base_domain}" ]]; then
            url="https://campaigns.${base_domain}"
          fi
          if [[ -z "${url}" || "${url}" == *".example.invalid"* ]]; then
            echo "Skipping HTTP verify: PUBLIC_URL is placeholder (${url:-empty})"
            exit 0
          fi
          for i in $(seq 1 10); do
            code=$(curl -s -o /dev/null -w "%{http_code}" -m 10 "${url}" || true)
            echo "attempt $i: ${url} -> $code"
            if [[ "$code" == "200" || "$code" == "307" || "$code" == "302" ]]; then
              exit 0
            fi
            sleep 6
          done
          echo "campaigns-ui did not respond cleanly at ${url}"
          exit 1
        '''
      }
    }

    stage('Publish chart') {
      when { anyOf { branch 'develop'; branch 'staging' } }
      steps {
        catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
          withCredentials([usernamePassword(credentialsId: 'oan-helm-fork-token', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
            sh 'python3 ci/package_chart.py publish'
          }
        }
      }
    }
  }

  post {
    failure {
      echo "campaigns-ui ${env.BRANCH_NAME} pipeline failed. Check the stage logs above."
    }
  }
}
