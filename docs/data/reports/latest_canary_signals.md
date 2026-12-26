# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T05:22:30.433517+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7851` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7769` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6115` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.001` n `13`; crypto_alt avg `-0.1016` n `240`; crypto_major avg `-0.0396` n `8`; equity avg `0.0078` n `198`; fx avg `0.0016` n `6`; index avg `0.0003` n `27`; metal avg `-0.0023` n `21`; unknown avg `130.0767` n `1370`
- 1h: commodity avg `0.0147` n `13`; crypto_alt avg `0.2931` n `240`; crypto_major avg `0.3549` n `8`; equity avg `0.055` n `198`; fx avg `0.0017` n `6`; index avg `0.0011` n `27`; metal avg `0.0061` n `21`; unknown avg `49.2931` n `1354`
- 4h: commodity avg `-0.0322` n `13`; crypto_alt avg `-1.0117` n `240`; crypto_major avg `-1.7886` n `8`; equity avg `-0.1771` n `198`; fx avg `0.0155` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0035` n `21`; unknown avg `4.0147` n `1332`
- 24h: commodity avg `0.0955` n `13`; crypto_alt avg `-0.563` n `240`; crypto_major avg `-1.4695` n `8`; equity avg `-0.3305` n `198`; fx avg `0.0207` n `6`; index avg `-0.0458` n `27`; metal avg `0.0261` n `21`; unknown avg `11.2041` n `1064`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
