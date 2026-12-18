# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T23:52:36.645835+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0031` n `13`; crypto_alt avg `0.1164` n `240`; crypto_major avg `0.0395` n `8`; equity avg `0.0521` n `170`; fx avg `-0.0007` n `6`; index avg `0.0007` n `27`; metal avg `0.0103` n `21`; unknown avg `-0.0528` n `1275`
- 1h: commodity avg `-0.0159` n `13`; crypto_alt avg `0.0155` n `240`; crypto_major avg `-0.051` n `8`; equity avg `0.1375` n `170`; fx avg `0.0047` n `6`; index avg `0.009` n `27`; metal avg `0.0028` n `21`; unknown avg `3.1118` n `1245`
- 4h: commodity avg `-0.013` n `13`; crypto_alt avg `0.4107` n `240`; crypto_major avg `0.7372` n `8`; equity avg `0.7202` n `170`; fx avg `0.0243` n `6`; index avg `-0.0097` n `27`; metal avg `0.0351` n `21`; unknown avg `180.5043` n `1059`
- 24h: commodity avg `0.0136` n `13`; crypto_alt avg `2.3659` n `240`; crypto_major avg `3.2383` n `8`; equity avg `3.1771` n `170`; fx avg `-0.0051` n `6`; index avg `0.2535` n `27`; metal avg `-0.1289` n `21`; unknown avg `196.1365` n `957`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
