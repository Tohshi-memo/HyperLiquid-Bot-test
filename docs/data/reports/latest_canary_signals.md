# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T17:52:44.468831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.97` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0226` n `13`; crypto_alt avg `0.0096` n `240`; crypto_major avg `-0.0537` n `8`; equity avg `-0.1707` n `206`; fx avg `-0.0048` n `6`; index avg `-0.0113` n `27`; metal avg `-0.0195` n `21`; unknown avg `-0.1877` n `1376`
- 1h: commodity avg `0.0724` n `13`; crypto_alt avg `-0.1672` n `240`; crypto_major avg `-0.264` n `8`; equity avg `-0.2449` n `206`; fx avg `0.0037` n `6`; index avg `-0.0237` n `27`; metal avg `-0.0458` n `21`; unknown avg `1.8844` n `1348`
- 4h: commodity avg `-0.624` n `13`; crypto_alt avg `-0.5318` n `240`; crypto_major avg `-0.298` n `8`; equity avg `0.322` n `206`; fx avg `-0.0425` n `6`; index avg `0.053` n `27`; metal avg `-0.0421` n `21`; unknown avg `29.2265` n `1298`
- 24h: commodity avg `-0.9198` n `13`; crypto_alt avg `-3.7945` n `240`; crypto_major avg `-2.9243` n `8`; equity avg `-1.7775` n `206`; fx avg `0.0576` n `6`; index avg `-0.0957` n `27`; metal avg `-0.5502` n `21`; unknown avg `15.702` n `987`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
