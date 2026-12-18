# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T19:52:26.935099+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0606` n `13`; crypto_alt avg `-0.0922` n `240`; crypto_major avg `-0.2329` n `8`; equity avg `0.0535` n `170`; fx avg `0.0061` n `6`; index avg `0.0135` n `27`; metal avg `0.0025` n `21`; unknown avg `1.0859` n `1279`
- 1h: commodity avg `-0.0701` n `13`; crypto_alt avg `-0.1803` n `240`; crypto_major avg `-0.234` n `8`; equity avg `-0.1499` n `170`; fx avg `0.038` n `6`; index avg `-0.0046` n `27`; metal avg `-0.0391` n `21`; unknown avg `-0.397` n `1259`
- 4h: commodity avg `-0.0684` n `13`; crypto_alt avg `1.3575` n `240`; crypto_major avg `1.3021` n `8`; equity avg `0.6401` n `170`; fx avg `0.0119` n `6`; index avg `0.0836` n `27`; metal avg `0.1774` n `21`; unknown avg `1.1879` n `1249`
- 24h: commodity avg `0.0078` n `13`; crypto_alt avg `0.2221` n `240`; crypto_major avg `-0.2099` n `8`; equity avg `0.5789` n `170`; fx avg `-0.0304` n `6`; index avg `0.0769` n `27`; metal avg `-0.3254` n `21`; unknown avg `-0.31` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
