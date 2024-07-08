# Basic usage
[Demo](https://github.com/benzookapi/shopify-deferred-purchase-sample-app/assets/899580/a94e9a3d-6a25-4659-9a5d-34b59b461723)

# Payment error testing with PayPal
<img width="686" alt="Screenshot 2023-09-19 at 22 36 23" src="https://github-production-user-asset-6210df.s3.amazonaws.com/899580/268975261-5f70d6c4-407f-48b2-a00c-bc3472947ab9.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T104332Z&X-Amz-Expires=300&X-Amz-Signature=d6aee446b3b31022d6ee561307606ae2e3d4fb16dfdd4258eeaa0c94ba237bda&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=663070638">

## Steps
- You can test the payment mandate error as [another subscription sample app](../../shopify-subscription-sample-app/wiki#payment-error-testing-with-paypal) does.
- Note that TBYB ships the product first to the customer for their free trial, but the payment mandate which happens on the due date is **NOT guaranteed to charge the amount successfully** because it does not use the authorisation at the checkout, but use the vaulted payment info to authorize and capture again. In this situation, pre-orders and subscriptions can pend the fulfillment if their payments fail, but TBYB cannot have that approach, so if the buyer cancel the used payment method as this PayPal example does or uses up the balance of their  prepaid card, etc., the merchant is possible to lose the product if they are malicious ignoring the backup invoice.

# New customer account my page which supports deferred purchase options natively
<img width="1193" alt="Screenshot 2023-09-20 at 8 12 38" src="https://github-production-user-asset-6210df.s3.amazonaws.com/899580/269119995-0aa956ef-1ea6-40b3-9fe5-0b7d52e3c272.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T104402Z&X-Amz-Expires=300&X-Amz-Signature=a41ee6c9e20cb68ac7f6fb56c639b55c69232945184922097e2f4544ab8f949f&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=663070638">


