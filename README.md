1-5. Full CD Pipeline

 .github/workflows/cd.yml
name: CD

on:
  workflow_run:
    workflows: ["CI"]
    branches: [main]
    types: [completed]

env:
  REGISTRY: yourusername
  IMAGE: my-app

jobs:
  deploy-dev:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    environment: dev
    outputs:
      sha: ${{ steps.vars.outputs.sha }}
    steps:
      - uses: actions/checkout@v4

  - name: Set vars
        id: vars
        run: echo "sha=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT

      - name: Deploy to dev
        run: |
          kubectl set image deployment/my-app \
            my-app=${{ env.REGISTRY }}/${{ env.IMAGE }}:${{ steps.vars.outputs.sha }} \
            -n dev
          kubectl rollout status deployment/my-app -n dev --timeout=120s

  verify-dev:
    needs: deploy-dev
    runs-on: ubuntu-latest
    steps:
      - name: Record previous image
        id: prev
        run: |
          echo "image=$(kubectl get deployment my-app -n dev \
            -o jsonpath='{.spec.template.spec.containers[0].image}')" >> $GITHUB_OUTPUT

  - name: Smoke check
        id: smoke
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" https://dev.placemux.com/health)
          echo "status=$response" >> $GITHUB_OUTPUT
          [ "$response" = "200" ]
        continue-on-error: true

      - name: Verify version
        id: version
        run: |
          deployed=$(curl -s https://dev.placemux.com/version | jq -r '.sha')
          [ "$deployed" = "${{ needs.deploy-dev.outputs.sha }}" ]
        continue-on-error: true

      - name: Rollback dev on failure
        if: steps.smoke.outputs.status != '200' || steps.version.outcome == 'failure'
        run: |
          kubectl set image deployment/my-app \
            my-app=${{ steps.prev.outputs.image }} -n dev
          kubectl rollout status deployment/my-app -n dev
          exit 1

  deploy-staging:
    needs: verify-dev
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Record previous image
        id: prev
        run: |
          echo "image=$(kubectl get deployment my-app -n staging \
            -o jsonpath='{.spec.template.spec.containers[0].image}')" >> $GITHUB_OUTPUT

   - name: Deploy to staging
        run: |
          kubectl set image deployment/my-app \
            my-app=${{ env.REGISTRY }}/${{ env.IMAGE }}:${{ needs.deploy-dev.outputs.sha }} \
            -n staging
          kubectl rollout status deployment/my-app -n staging --timeout=120s

      - name: Smoke check
        id: smoke
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" https://staging.placemux.com/health)
          echo "status=$response" >> $GITHUB_OUTPUT
          [ "$response" = "200" ]
        continue-on-error: true

      - name: Integration check
        id: integration
        run: npm run test:integration -- --env=staging
        continue-on-error: true

      - name: Rollback staging on failure
        if: steps.smoke.outputs.status != '200' || steps.integration.outcome == 'failure'
        run: |
          kubectl set image deployment/my-app \
            my-app=${{ steps.prev.outputs.image }} -n staging
          kubectl rollout status deployment/my-app -n staging
          exit 1

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Record previous image
        id: prev
        run: |
          echo "image=$(kubectl get deployment my-app -n production \
            -o jsonpath='{.spec.template.spec.containers[0].image}')" >> $GITHUB_OUTPUT

  - name: Canary deploy
        run: |
          kubectl set image deployment/my-app-canary \
            my-app=${{ env.REGISTRY }}/${{ env.IMAGE }}:${{ needs.deploy-dev.outputs.sha }} \
            -n production
          kubectl scale deployment my-app-canary --replicas=1 -n production
          kubectl scale deployment my-app --replicas=9 -n production
          kubectl rollout status deployment/my-app-canary -n production --timeout=120s

      - name: Canary smoke check
        id: canary
        run: |
          sleep 30
          response=$(curl -s -o /dev/null -w "%{http_code}" https://prod.placemux.com/health)
          echo "status=$response" >> $GITHUB_OUTPUT
          [ "$response" = "200" ]
        continue-on-error: true

      - name: Rollback canary on failure
        if: steps.canary.outputs.status != '200'
        run: |
          kubectl scale deployment my-app-canary --replicas=0 -n production
          kubectl scale deployment my-app --replicas=10 -n production
          exit 1

      - name: Full rollout
        if: steps.canary.outputs.status == '200'
        run: |
          kubectl set image deployment/my-app \
            my-app=${{ env.REGISTRY }}/${{ env.IMAGE }}:${{ needs.deploy-dev.outputs.sha }} \
            -n production
          kubectl rollout status deployment/my-app -n production --timeout=180s
          kubectl scale deployment my-app-canary --replicas=0 -n production

      - name: Final smoke check
        id: final
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" https://prod.placemux.com/health)
          echo "status=$response" >> $GITHUB_OUTPUT
          [ "$response" = "200" ]
        continue-on-error: true

      - name: Rollback prod on failure
        if: steps.final.outputs.status != '200'
        run: |
          kubectl set image deployment/my-app \
            my-app=${{ steps.prev.outputs.image }} -n production
          kubectl rollout status deployment/my-app -n production
          exit 1

        <img width="1536" height="1024" alt="ss1701" src="https://github.com/user-attachments/assets/9f8b3802-4554-44a1-9798-7f710524ac87" />
