# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T13:52:30.853065+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `0.0731` n `240`; crypto_major avg `0.2043` n `8`; equity avg `0.03` n `170`; fx avg `-0.0008` n `6`; index avg `0.0015` n `27`; metal avg `0.0053` n `21`; unknown avg `-0.2112` n `1288`
- 1h: commodity avg `0.0401` n `13`; crypto_alt avg `-0.1046` n `240`; crypto_major avg `0.1576` n `8`; equity avg `0.0514` n `170`; fx avg `0.0039` n `6`; index avg `0.0063` n `27`; metal avg `-0.0123` n `21`; unknown avg `0.5226` n `1274`
- 4h: commodity avg `0.0283` n `13`; crypto_alt avg `-0.4525` n `240`; crypto_major avg `-0.0753` n `8`; equity avg `0.0375` n `170`; fx avg `0.0074` n `6`; index avg `0.0051` n `27`; metal avg `-0.0114` n `21`; unknown avg `0.6988` n `1228`
- 24h: commodity avg `-0.0086` n `13`; crypto_alt avg `4.5738` n `240`; crypto_major avg `6.7314` n `8`; equity avg `3.3948` n `170`; fx avg `-0.0515` n `6`; index avg `0.2414` n `27`; metal avg `0.2163` n `21`; unknown avg `4.6377` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
