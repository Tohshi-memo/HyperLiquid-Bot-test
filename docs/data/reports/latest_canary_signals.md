# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T05:22:31.071272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `0.0581` n `240`; crypto_major avg `0.0316` n `8`; equity avg `-0.0023` n `170`; fx avg `-0.0014` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0051` n `21`; unknown avg `0.0236` n `1282`
- 1h: commodity avg `-0.0155` n `13`; crypto_alt avg `0.2379` n `240`; crypto_major avg `-0.1047` n `8`; equity avg `0.0277` n `170`; fx avg `-0.0014` n `6`; index avg `0.0056` n `27`; metal avg `-0.0113` n `21`; unknown avg `64.2089` n `1256`
- 4h: commodity avg `-0.0749` n `13`; crypto_alt avg `1.1135` n `240`; crypto_major avg `0.9422` n `8`; equity avg `0.1572` n `170`; fx avg `0.0048` n `6`; index avg `0.0278` n `27`; metal avg `0.0163` n `21`; unknown avg `8.0427` n `1229`
- 24h: commodity avg `-0.06` n `13`; crypto_alt avg `3.9649` n `240`; crypto_major avg `5.6247` n `8`; equity avg `3.8559` n `170`; fx avg `0.0204` n `6`; index avg `0.2943` n `27`; metal avg `0.0589` n `21`; unknown avg `238.0621` n `949`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
