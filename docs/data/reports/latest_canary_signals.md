# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T23:39:36.118643+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.26` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1235` n `13`; crypto_alt avg `0.2623` n `240`; crypto_major avg `0.2136` n `8`; equity avg `0.0408` n `206`; fx avg `-0.0034` n `6`; index avg `-0.0067` n `27`; metal avg `0.0598` n `21`; unknown avg `0.2553` n `1398`
- 1h: commodity avg `-0.0762` n `13`; crypto_alt avg `0.6447` n `240`; crypto_major avg `0.7738` n `8`; equity avg `0.2348` n `206`; fx avg `-0.0234` n `6`; index avg `0.0192` n `27`; metal avg `0.1051` n `21`; unknown avg `0.6447` n `1376`
- 4h: commodity avg `-0.061` n `13`; crypto_alt avg `1.1332` n `240`; crypto_major avg `0.9325` n `8`; equity avg `0.4039` n `206`; fx avg `-0.0081` n `6`; index avg `0.0206` n `27`; metal avg `0.1022` n `21`; unknown avg `0.3615` n `1176`
- 24h: commodity avg `-0.5861` n `13`; crypto_alt avg `-0.6093` n `240`; crypto_major avg `-0.4113` n `8`; equity avg `-0.5339` n `206`; fx avg `0.0639` n `6`; index avg `0.0204` n `27`; metal avg `-0.1653` n `21`; unknown avg `8.0203` n `931`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
