# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T22:52:29.051953+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0045` n `13`; crypto_alt avg `0.1762` n `240`; crypto_major avg `0.2316` n `8`; equity avg `0.0494` n `206`; fx avg `-0.0029` n `6`; index avg `0.0045` n `27`; metal avg `0.0015` n `21`; unknown avg `1.0745` n `1371`
- 1h: commodity avg `0.0095` n `13`; crypto_alt avg `0.1532` n `240`; crypto_major avg `-0.1084` n `8`; equity avg `0.0678` n `206`; fx avg `0.0049` n `6`; index avg `0.0022` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.2131` n `1347`
- 4h: commodity avg `-0.0136` n `13`; crypto_alt avg `-0.3191` n `240`; crypto_major avg `-0.6886` n `8`; equity avg `0.2311` n `206`; fx avg `-0.0051` n `6`; index avg `0.0051` n `27`; metal avg `-0.007` n `21`; unknown avg `1.1276` n `1243`
- 24h: commodity avg `-0.0687` n `13`; crypto_alt avg `-0.7349` n `240`; crypto_major avg `-1.3436` n `8`; equity avg `0.1106` n `203`; fx avg `0.0206` n `6`; index avg `-0.008` n `27`; metal avg `-0.0287` n `21`; unknown avg `110.3495` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
