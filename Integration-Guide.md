# Integration Guide

## Overview
This guide walks you through the process of integrating fleXRP into your application. Whether you're building a new application or adding XRP payment capabilities to an existing one, this guide will help you get started.

## Quick Start

### 1. Installation

#### Using pip
```bash
pip install flexrp-sdk
```

#### Using npm
```bash
npm install @flexrp/sdk
```

### 2. Basic Setup

#### Python
```python
from flexrp import FlexRP

client = FlexRP(api_key='your_api_key')
```

#### JavaScript
```javascript
import { FlexRP } from '@flexrp/sdk';

const client = new FlexRP('your_api_key');
```

## Implementation Guide

### 1. Create a Payment Request

#### Python Example
```python
payment = client.payments.create({
    'amount': '100.00',
    'currency': 'XRP',
    'description': 'Order #1234',
    'callback_url': 'https://your-domain.com/webhook'
})

payment_address = payment.xrp_address
payment_id = payment.id
```

#### JavaScript Example
```javascript
const payment = await client.payments.create({
    amount: '100.00',
    currency: 'XRP',
    description: 'Order #1234',
    callback_url: 'https://your-domain.com/webhook'
});

const paymentAddress = payment.xrp_address;
const paymentId = payment.id;
```

### 2. Handle Webhooks

#### Python Flask Example
```python
from flask import Flask, request

app = Flask(__name__)

@app.route('/webhook', methods=['POST'])
def handle_webhook():
    event = request.json
    
    if event['type'] == 'payment.completed':
        payment_id = event['data']['payment_id']
        # Update order status
        
    return '', 200
```

#### Node.js Express Example
```javascript
const express = require('express');
const app = express();

app.post('/webhook', express.json(), (req, res) => {
    const event = req.body;
    
    if (event.type === 'payment.completed') {
        const paymentId = event.data.payment_id;
        // Update order status
    }
    
    res.sendStatus(200);
});
```

## Common Integration Scenarios

### E-commerce Integration

#### WooCommerce Plugin
```php
// Add payment gateway
add_filter('woocommerce_payment_gateways', 'add_flexrp_gateway');

function add_flexrp_gateway($gateways) {
    $gateways[] = 'WC_FlexRP_Gateway';
    return $gateways;
}
```

#### Shopify Integration
```javascript
// Create payment button
const paymentButton = document.createElement('button');
paymentButton.addEventListener('click', async () => {
    const payment = await client.payments.create({
        amount: cart.total,
        currency: 'XRP'
    });
    // Handle payment flow
});
```

### Point of Sale Integration

```python
class POSTerminal:
    def __init__(self):
        self.client = FlexRP('your_api_key')
    
    def create_payment(self, amount):
        payment = self.client.payments.create({
            'amount': amount,
            'currency': 'XRP'
        })
        return self.generate_qr_code(payment.xrp_address)
```

## Best Practices

### Security
1. **API Key Management**
   - Store API keys securely
   - Use environment variables
   - Rotate keys periodically

2. **Webhook Security**
   - Validate webhook signatures
   - Use HTTPS endpoints
   - Implement retry logic

### Error Handling
```python
try:
    payment = client.payments.create({...})
except FlexRPError as e:
    if e.code == 'insufficient_funds':
        # Handle insufficient funds
    elif e.code == 'invalid_amount':
        # Handle invalid amount
    else:
        # Handle other errors
```

### Rate Limiting
```python
from time import sleep

def create_payment_with_retry(client, payment_data, max_retries=3):
    for attempt in range(max_retries):
        try:
            return client.payments.create(payment_data)
        except RateLimitError:
            if attempt == max_retries - 1:
                raise
            sleep(2 ** attempt)
```

## Testing

### Sandbox Environment
```python
client = FlexRP(
    api_key='test_key',
    environment='sandbox'
)
```

### Test Accounts
```python
TEST_WALLET = 'rPT1Sjq2YGrBMTttX4GZHjKu9dyfzbpAYe'
TEST_AMOUNT = '100.00'
```

## Monitoring and Debugging

### Logging
```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger('flexrp')

try:
    payment = client.payments.create({...})
except Exception as e:
    logger.error(f"Payment failed: {str(e)}")
```

### Transaction Monitoring
```python
def monitor_transaction(payment_id):
    while True:
        status = client.payments.get(payment_id)
        if status.status in ['completed', 'failed']:
            break
        sleep(5)
```

## Advanced Features

### Batch Payments
```python
payments = client.payments.create_batch([
    {'amount': '100.00', 'recipient': 'user1'},
    {'amount': '200.00', 'recipient': 'user2'}
])
```

### Custom Integration
```python
class CustomIntegration:
    def __init__(self, client):
        self.client = client
    
    def process_payment(self, order):
        payment = self.client.payments.create({
            'amount': order.total,
            'metadata': {'order_id': order.id}
        })
        return self.handle_payment_flow(payment)
```

## Troubleshooting

### Common Issues
1. API Connection Issues
2. Webhook Delivery Problems
3. Payment Status Updates
4. Rate Limiting

### Support Resources
- [GitHub Issues](https://github.com/fleXRPL/fleXRP/issues)
- [API Status](https://status.flexrp.com)
- [Developer Forum](https://github.com/fleXRPL/fleXRP/discussions)

---

*This documentation is maintained by the fleXRP team.*