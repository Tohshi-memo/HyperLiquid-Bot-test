# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T23:22:29.755915+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6278` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5736` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0455` n `13`; crypto_alt avg `-0.2155` n `240`; crypto_major avg `-0.3379` n `8`; equity avg `-0.0928` n `170`; fx avg `-0.0038` n `6`; index avg `-0.0063` n `27`; metal avg `-0.0413` n `21`; unknown avg `3.1894` n `1279`
- 1h: commodity avg `-0.0537` n `13`; crypto_alt avg `-0.4407` n `240`; crypto_major avg `-0.572` n `8`; equity avg `-0.4671` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0607` n `27`; metal avg `-0.0398` n `21`; unknown avg `3.4737` n `1245`
- 4h: commodity avg `0.0243` n `13`; crypto_alt avg `-0.9561` n `240`; crypto_major avg `-1.7281` n `8`; equity avg `-1.3365` n `170`; fx avg `0.0174` n `6`; index avg `-0.1003` n `27`; metal avg `-0.1545` n `21`; unknown avg `4.5265` n `1197`
- 24h: commodity avg `0.2499` n `13`; crypto_alt avg `4.5612` n `240`; crypto_major avg `3.5702` n `8`; equity avg `3.0122` n `170`; fx avg `-0.1169` n `6`; index avg `0.3329` n `27`; metal avg `0.4567` n `21`; unknown avg `289.6239` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1871`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.172`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1631`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
